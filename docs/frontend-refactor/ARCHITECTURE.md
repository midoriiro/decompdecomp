# Target frontend architecture

Status: preliminary direction, not an approved detailed design.

React + TypeScript frontend built with Vite, using Base UI, Tailwind CSS, Remix Icon and Zustand. A dedicated frontend synchronization layer communicates with the existing Python APIs and preserves current polling behavior. No backend changes are planned.

A feature-oriented layout and separation of UI, API client, state and synchronization are proposed. Exact folder structure and boundaries will be determined after the audit. Development and production integration must preserve existing application behavior and Windows distribution.

See [decisions](DECISIONS.md) and [roadmap](ROADMAP.md). Detailed design is deferred.
