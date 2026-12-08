---
name: convex-acting-as
description: "Template for Convex apps. Remix it to give a canvas frame a dev-only \"view as user\" switcher that reads the app's own queries as a chosen user. Includes a minimal Convex app (users and per-user notes), the Definition recipe that provisions its deployment, and the frame. Acting as works only on a deployment Bloom provisions; an attached deployment is read-only and refuses it."
---

# Convex "Acting as" template

A frame that shows a Convex app the way one of its users sees it. The switcher lists the app's
users through an internal query, and reads the app's own public query as the user you pick, with
Convex's admin acting-as identity (`setAdminAuth(key, identity)`) on the deployment's `readKey`.
Use it to check per-user data, permissions and empty states without signing in as each user.

## The rule: provisioned deployments only

- **Acting as works only on a deployment Bloom provisions for the Environment**
  (`convex.provision()`). Bloom created that deployment for this Project, so reading it as its
  users stays inside the Project. It can still hold real users' data (a hosted Environment's
  deployment is a production one): treat acting as like the admin access it is.
- **An attached deployment is read-only** (`convex.attach()`). Frames read it as the admin and
  nothing else: no writes, and no acting as a user. The canvas proxy refuses an acting-as identity
  on an attached deployment's key by name, `canvas_proxy_convex_acting_as_attached`, and the frame
  shows that notice. Never attach a deployment to use this template.
- **It is optional code on top of the plain layout.** A Project's default layout stays a plain
  `ConvexProvider` on the app's own auth. The switcher builds its own clients inside its frame, so
  nothing else on the canvas acts as anyone.

## Remix it

1. Commit the app files below to the Branch's repository, under `acting-as/`, with your own
   repository tools (Bloom MCP's `bloom:repo/` is read-only). To add the pattern to an existing
   app instead, copy `convex/actingAs/`, spread `actingAsTables` into its schema, and point
   `notes:mine` at the app's own per-user query.
2. Add the recipe to `bloom:def/project.ts` with `write_files` and run `apply_definition`. The
   Devbox pushes the app to the provisioned deployment and runs the demo seed once.
3. Write the frame to a canvas page with `write_files`.
4. Make an Environment on the `actingAs` recipe, set up `backend.management` with Bloom's
   account, and pick it for the Branch. Open the frame and pick a user.

Match the identity to the app's auth. The app below reads only `identity.subject`. An app on
Convex Auth expects `subject` `"<userId>|<sessionId>"` and `issuer` its `CONVEX_SITE_URL`; an app
on Clerk expects its own user id as `subject`. Change the identity the frame builds in `ActingAs`,
not the app.

## Files

### Repository: the app

Write each file under `acting-as/` in the Project's repository.

````json file=acting-as/package.json
{
  "name": "acting-as",
  "private": true,
  "dependencies": {
    "convex": "1.32.0"
  }
}
````
````ts file=acting-as/convex/actingAs/tables.ts
import { defineTable } from "convex/server";
import { v } from "convex/values";

/**
 * The tables the "Acting as" template adds. Spread them into the app's own schema:
 * `defineSchema({ ...yourTables, ...actingAsTables })`.
 */
export const actingAsTables = {
    users: defineTable({ subject: v.string(), name: v.string(), email: v.string() }).index(
        "by_subject",
        ["subject"]
    ),
    notes: defineTable({
        userId: v.id("users"),
        title: v.string(),
        body: v.string(),
        private: v.boolean(),
    }).index("by_user", ["userId"]),
};
````
````ts file=acting-as/convex/schema.ts
import { defineSchema } from "convex/server";
import { actingAsTables } from "./actingAs/tables";

export default defineSchema({ ...actingAsTables });
````
````ts file=acting-as/convex/actingAs/users.ts
import { internalQuery } from "../_generated/server";

/**
 * Every user of the app, for the dev-only "view as user" switcher. Internal: only a client
 * authenticated with the deployment's admin key reads it, never a signed-in user.
 */
export const list = internalQuery({
    args: {},
    handler: async (ctx) =>
        (await ctx.db.query("users").take(500))
            .map((user) => ({ subject: user.subject, name: user.name, email: user.email }))
            .sort((a, b) => a.name.localeCompare(b.name)),
});
````
````ts file=acting-as/convex/actingAs/seed.ts
import { v } from "convex/values";
import { internal } from "../_generated/api";
import { internalAction, internalMutation } from "../_generated/server";

const USERS = 120;
/** Users per mutation: at most 720 notes, far under one mutation's time and write limits. */
const BATCH = 8;
const BODY_CHARS = 400;
const name = (index: number) => "Demo user " + String(index).padStart(3, "0");
const subjectOf = (index: number) => "demo-user-" + index;
const emailOf = (index: number) => subjectOf(index) + "@acting-as.example";
const noteCount = (index: number) => 10 + (index % 9) * 10;
const titleOf = (index: number, note: number) => "Note " + note + " of " + name(index);

/** Users `from` to `from + BATCH`, each with its notes; a user that exists is skipped. */
export const batch = internalMutation({
    args: { from: v.number() },
    handler: async (ctx, args) => {
        let written = 0;
        for (let index = args.from; index < Math.min(args.from + BATCH, USERS); index++) {
            const subject = subjectOf(index);
            const existing = await ctx.db
                .query("users")
                .withIndex("by_subject", (q) => q.eq("subject", subject))
                .unique();
            if (existing !== null) continue;
            const userId = await ctx.db.insert("users", {
                subject,
                name: name(index),
                email: emailOf(index),
            });
            for (let note = 0; note < noteCount(index); note++) {
                const title = titleOf(index, note);
                await ctx.db.insert("notes", {
                    userId,
                    title,
                    body: (title + ". ").repeat(Math.ceil(BODY_CHARS / (title.length + 2))).slice(0, BODY_CHARS),
                    private: note % 3 === 0,
                });
                written++;
            }
        }
        return written;
    },
});

/**
 * The demo world: 120 users with 10 to 90 notes each. Run once by the Devbox after its
 * push (`npx convex run actingAs/seed:demo`); a second run writes nothing.
 */
export const demo = internalAction({
    args: {},
    handler: async (ctx) => {
        let written = 0;
        for (let from = 0; from < USERS; from += BATCH)
            written += await ctx.runMutation(internal.actingAs.seed.batch, { from });
        return written;
    },
});
````
````ts file=acting-as/convex/notes.ts
import { query } from "./_generated/server";

/**
 * The app's own read: the signed-in user's notes, newest first. It knows the user only through
 * `ctx.auth.getUserIdentity()`, so the switcher's acting-as identity is what it sees.
 */
export const mine = query({
    args: {},
    handler: async (ctx) => {
        const identity = await ctx.auth.getUserIdentity();
        if (identity === null) return { as: null, name: null, total: 0, notes: [] };
        const user = await ctx.db
            .query("users")
            .withIndex("by_subject", (q) => q.eq("subject", identity.subject))
            .unique();
        if (user === null) return { as: identity.subject, name: null, total: 0, notes: [] };
        const notes = await ctx.db
            .query("notes")
            .withIndex("by_user", (q) => q.eq("userId", user._id))
            .order("desc")
            .collect();
        return {
            as: identity.subject,
            name: user.name,
            total: notes.length,
            notes: notes
                .slice(0, 50)
                .map((note) => ({ _id: note._id, title: note.title, private: note.private })),
        };
    },
});
````
````text file=acting-as/.gitignore
node_modules/
.env.local
````

### Definition

Add this recipe to `bloom:def/project.ts` (`environments`), or use the whole file in a
Project with no Definition yet. Then `apply_definition`.

````ts file=bloom:def/project.ts
import { canvas, defineEnvironmentRecipe, defineProject, devbox } from "@bloom/project";
import { convex } from "@bloom/project/convex";

export default defineProject({
    environments: {
        actingAs: defineEnvironmentRecipe({
            components: () => {
                // Acting as a user needs a deployment Bloom provisions: an attached one is read-only.
                const backend = convex.provision({ per: "environment" });
                const workspace = devbox({
                    repository: { path: "repo" },
                    setup: { command: "cd acting-as && npm install --no-audit --no-fund --loglevel=error" },
                    services: {
                        convexSync: {
                            command: "cd acting-as && (npx convex dev --once --typecheck disable --tail-logs disable && npx convex run actingAs/seed:demo && touch /tmp/acting-as-pushed || touch /tmp/acting-as-push-failed); exec sleep infinity",
                            readiness: { command: "for i in $(seq 1 85); do test -f /tmp/acting-as-pushed && exit 0; test -f /tmp/acting-as-push-failed && exit 1; sleep 2; done; exit 1" },
                            env: { CONVEX_DEPLOYMENT: backend.deploymentName },
                        },
                    },
                });
                const ui = canvas({
                    env: { CONVEX_URL: backend.url, CONVEX_READ_KEY: backend.readKey },
                    secretHosts: { CONVEX_READ_KEY: [backend.url] },
                });
                return { components: { backend, workspace, ui } };
            },
        }),
    },
});
````

### Frame

Write it to any canvas page with `write_files` (`kind: "artboard"`).

````tsx file=bloom:file/ActingAsSwitcher.tsx
import { ConvexProvider, ConvexReactClient, useQuery } from "convex/react";
import { makeFunctionReference } from "convex/server";
import { Component, useCallback, useEffect, useMemo, useState, type ReactNode } from "react";

// DEV ONLY. "Acting as" reads the app as a chosen user with the deployment's admin key. It works
// on a deployment Bloom provisions for this Environment (convex.provision()); on an attached
// deployment (convex.attach()) the canvas proxy refuses it: canvas_proxy_convex_acting_as_attached.
type AppUser = { subject: string; name: string; email: string };
type Mine = { as: string | null; name: string | null; total: number; notes: Array<{ _id: string; title: string; private: boolean }> };
const listUsers = makeFunctionReference<"query", Record<string, never>, AppUser[]>("actingAs/users:list");
const mine = makeFunctionReference<"query", Record<string, never>, Mine>("notes:mine");

const url = process.env.CONVEX_URL!;
const key = process.env.CONVEX_READ_KEY!;
/** After this many reconnects the deployment has refused the client: stop, and say so. */
const MAX_RETRIES = 3;
/** Convex's own admin auth (its dashboard and CLI use it); its type is marked internal. */
type AdminAuth = { setAdminAuth(token: string, actingAs?: Record<string, string>): void };

/**
 * A client on the admin key, acting as `identity` when one is given. The effect owns it: one per
 * identity, closed when it changes or the frame unmounts. A refused socket (the canvas proxy
 * closes it by name) would reconnect forever, so past MAX_RETRIES it is closed and `onRefused` runs.
 */
function useAdminClient(identity: Record<string, string> | null, onRefused: () => void) {
    const [client, setClient] = useState<ConvexReactClient | null>(null);
    const subject = identity === null ? "" : identity.subject;
    useEffect(() => {
        const next = new ConvexReactClient(url);
        (next as unknown as AdminAuth).setAdminAuth(key, identity ?? undefined);
        setClient(next);
        const watch = setInterval(() => {
            if (next.connectionState().connectionRetries < MAX_RETRIES) return;
            clearInterval(watch);
            void next.close();
            setClient(null);
            onRefused();
        }, 500);
        return () => {
            clearInterval(watch);
            setClient(null);
            void next.close();
        };
    }, [subject]);
    return client;
}

class Boundary extends Component<{ onError: (message: string) => void; children: ReactNode }, { failed: boolean }> {
    state = { failed: false };
    static getDerivedStateFromError() {
        return { failed: true };
    }
    componentDidCatch(error: unknown) {
        this.props.onError(error instanceof Error ? error.message : String(error));
    }
    render() {
        return this.state.failed ? null : this.props.children;
    }
}

function Users({ onUsers, onPick, viewing }: { onUsers: (count: number) => void; onPick: (user: AppUser) => void; viewing: string }) {
    const users = useQuery(listUsers, {});
    useEffect(() => {
        if (users !== undefined) onUsers(users.length);
    }, [users, onUsers]);
    if (users === undefined) return <p style={{ fontSize: 12 }}>Loading users…</p>;
    return (
        <div style={{ display: "flex", flexWrap: "wrap", gap: 4, maxHeight: 120, overflow: "auto" }}>
            {users.map((user) => (
                <button key={user.subject} data-testid="convex-acting-as-user" data-acting-as-subject={user.subject} onClick={() => onPick(user)} style={{ fontSize: 11, padding: "2px 6px", borderRadius: 6, border: "1px solid #d0d5dd", background: viewing === user.subject ? "#eef4ff" : "#fff" }}>
                    {user.name}
                </button>
            ))}
        </div>
    );
}

function Notes({ onMine }: { onMine: (value: Mine) => void }) {
    const value = useQuery(mine, {});
    useEffect(() => {
        if (value !== undefined) onMine(value);
    }, [value, onMine]);
    if (value === undefined) return <p style={{ fontSize: 12 }}>Loading as this user…</p>;
    return (
        <ul style={{ margin: 0, paddingLeft: 16, fontSize: 12, maxHeight: 360, overflow: "auto" }}>
            {value.notes.map((note) => (
                <li key={note._id} data-testid="convex-acting-as-note" data-acting-as-note-title={note.title}>
                    {note.private ? "(private) " : ""}{note.title}
                </li>
            ))}
        </ul>
    );
}

// Keyed by the user: a new user gets a new client, never the previous one (closed) for a render.
function ActingAs({ user, onMine, onError }: { user: AppUser; onMine: (value: Mine) => void; onError: (message: string) => void }) {
    const identity = useMemo(() => ({ subject: user.subject, issuer: "https://acting-as.bloom.template", name: user.name, email: user.email }), [user]);
    const client = useAdminClient(identity, () => onError("The deployment refused this view. Acting as a user works only on a deployment Bloom provisions; see the frame's notice."));
    if (client === null) return null;
    return (
        <ConvexProvider client={client}>
            <Boundary key={user.subject} onError={onError}>
                <Notes onMine={onMine} />
            </Boundary>
        </ConvexProvider>
    );
}

export default function ActingAsSwitcher() {
    const [users, setUsers] = useState<{ state: string; count: number }>({ state: "loading", count: 0 });
    const [user, setUser] = useState<AppUser | null>(null);
    const [notes, setNotes] = useState<{ state: string; for: string; total: number; shown: number }>({ state: "idle", for: "", total: 0, shown: 0 });
    const [error, setError] = useState("");
    const onUsers = useCallback((count: number) => setUsers({ state: "ready", count }), []);
    const onUsersError = useCallback((message: string) => {
        setUsers({ state: "error", count: 0 });
        setError(message);
    }, []);
    const onMine = useCallback((value: Mine) => setNotes({ state: "ready", for: value.as ?? "", total: value.total, shown: value.notes.length }), []);
    const onNotesError = useCallback((message: string) => {
        setNotes({ state: "error", for: "", total: 0, shown: 0 });
        setError(message);
    }, []);
    const admin = useAdminClient(null, () => onUsersError("The deployment refused this view. Acting as a user works only on a deployment Bloom provisions; see the frame's notice."));
    const pick = (next: AppUser) => {
        setUser(next);
        setError("");
        setNotes({ state: "loading", for: "", total: 0, shown: 0 });
    };
    return (
        <main data-testid="convex-acting-as" data-acting-as-users-state={users.state} data-acting-as-users={String(users.count)} data-acting-as-viewing={user?.subject ?? ""} data-acting-as-notes-state={notes.state} data-acting-as-notes-for={notes.for} data-acting-as-notes-total={String(notes.total)} data-acting-as-notes={String(notes.shown)} data-acting-as-error={error.slice(0, 200)} style={{ padding: 14, fontFamily: "Inter, system-ui, sans-serif", height: "100%", overflow: "auto", boxSizing: "border-box", display: "flex", flexDirection: "column", gap: 8 }}>
            <p style={{ margin: 0, padding: "6px 8px", borderRadius: 6, background: "#fffaeb", color: "#b54708", fontSize: 11 }}>
                Dev only: viewing as a user with this deployment's admin key. Works on a deployment Bloom provisions; an attached one is read-only and refuses it.
            </p>
            <h2 style={{ margin: 0, fontSize: 15 }}>{user === null ? "View as user" : "Viewing as " + user.name}</h2>
            {admin === null ? null : (
                <ConvexProvider client={admin}>
                    <Boundary onError={onUsersError}>
                        <Users onUsers={onUsers} onPick={pick} viewing={user?.subject ?? ""} />
                    </Boundary>
                </ConvexProvider>
            )}
            {user === null ? null : <ActingAs key={user.subject} user={user} onMine={onMine} onError={onNotesError} />}
            {error === "" ? null : <p style={{ margin: 0, fontSize: 12, color: "#b42318" }}>{error}</p>}
        </main>
    );
}
````
