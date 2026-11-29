<p align="center">
  <img src="docs/readme/cortex-archivist.webp" alt="Violet nautilus archivist holding a notched memory tile" width="220">
</p>

<h1 align="center">Cortex Lab</h1>

<p align="center"><strong>Build a personal AI that can retrieve earlier context and explain how it informs a new answer.</strong></p>

Cortex Lab brings memory ingestion, hybrid retrieval, and routed reasoning together in one research application. The repository includes a FastAPI service, web frontend, and Expo mobile client. Local and hosted configurations have different provider and storage settings.

## Trace a memory

[Vision and implementation plan](Vision-Plan.md) describes how ingested context is stored and retrieved. The [agentic RAG design](Agentic-RAG-Architecture.md) describes retrieval tiers, the wiki layer, and when a query should be escalated. Start at [the FastAPI service](backend/server.py) to follow the implementation, or [the Expo client](mobile/App.tsx) for the mobile entry point.

## Try or run Cortex Lab

Open the [hosted frontend](https://cortex-frontend-t53t.onrender.com). [The Render configuration](render.yaml) sets the service root and environment, including a hosted mode that skips the local model. For a local development environment, see the [full setup and runtime notes](https://github.com/Suraj-creation/Cortex-Lab/blob/0e2f2197e5ca6bb63505e9f6ab31b712091f793e/README.md) and the [command reference](USAGE_GUIDE.sh). Local inference depends on the model and the available hardware.

## Author

Project by [Suraj Kumar](https://github.com/Suraj-creation).
