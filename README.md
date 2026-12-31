# Awesome Shimi

A curated list of awesome agent-related resources: frameworks, skills, tools, articles, and events.

Inspired by [awesome-rust](https://github.com/rust-unofficial/awesome-rust). Contributions are welcome, see [CONTRIBUTING.md](CONTRIBUTING.md).

## Contents

- [Agent frameworks and runtimes](#agent-frameworks-and-runtimes)
- [Claude Code](#claude-code)
- [Skills](#skills)
- [Token saving](#token-saving)
- [Memory and knowledge](#memory-and-knowledge)
- [Protocols and standards](#protocols-and-standards)
- [Spec-driven development](#spec-driven-development)
- [Agent tools and apps](#agent-tools-and-apps)
- [Motion capture and hand tracking](#motion-capture-and-hand-tracking)
- [Design patterns and architecture](#design-patterns-and-architecture)
- [Security](#security)
- [RAG](#rag)
- [Articles and news](#articles-and-news)
- [Posts and guides](#posts-and-guides)
- [Podcasts and video](#podcasts-and-video)
- [Events](#events)

## Agent frameworks and runtimes

- [agent-core](https://github.com/openJiuwen-ai/agent-core) - openJiuwen agent framework with Skill packages and a Permission Engine.
- [Frameworks, runtimes, and harnesses](https://share.google/rSgdg1jsMdW1715aP) - LangChain docs that sort out the differences between agent frameworks, runtimes, and harnesses.
- [Hermes Agent](https://github.com/NousResearch/hermes-agent) - Agent runtime with a gateway and plugin system.
- [jiuwenswarm](https://github.com/openJiuwen-ai/jiuwenswarm) - Multi-agent swarm built on agent-core.
- [LangGraph](https://github.com/langchain-ai/langgraph) - Graph-based framework for stateful agents.
- [NanoClaw](https://github.com/gavrielc/nanoclaw) - OpenClaw-style personal agent that runs inside Docker instead of on the whole machine.
- [OpenClaw (Clawdbot)](https://share.google/pBkMnYFhWhVuEaKMJ) - Article on the open-source home-run AI agent that took off in early 2026.
- [Perplexity "Computer"](https://share.google/z5W85fXdr96lxd8Qb) - Ars Technica on an agent that assigns work to other AI agents.

## Claude Code

- [4 extremely useful Claude Code skills that have nothing to do with coding](https://share.google/JP0hTI7ZPUmThIo94) - MakeUseOf on four non-coding skills: Remotion for programmatic video, OfficeCLI for Word/Excel/PowerPoint, Codebase to Course for turning a repo into an interactive course, and Teach for personal tutoring.
- [Claude Code: The Complete Guide](https://sidbharath.com/blog/claude-code-the-complete-guide/) - Long guide to using Claude Code.
- [Claude Code /voice](https://share.google/uWPHbrWbDc3XVjH89) - Hands-on test of voice input in Claude Code.
- [Claude Code updates](https://letsai.co.il/claude-code-updates/) - Hebrew roundup of Claude Code changes.
- [How I structure Claude Code projects (CLAUDE.md)](https://www.reddit.com/r/ClaudeAI/comments/1r66oo0/how_i_structure_claude_code_projects_claudemd/) - Reddit thread on project layout and CLAUDE.md.
- [How to turn Claude Code into a small dev team (GStack)](https://share.google/UBm2ZaH3fqlXcIdym) - Guide to the GStack setup by the Y Combinator CEO.
- [I stopped approving Claude Code's commands](https://share.google/QsmoegaXqNyfcLPgz) - On the built-in sandbox for Claude Code, Linux and macOS.

## Skills

- [Agent Skills (MCP ext-apps)](https://share.google/byw7q1bWsUPLPTd2E) - Docs for building apps through MCP in `@modelcontextprotocol/ext-apps`.
- [ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) - Skills for video editing with ffmpeg.
- [GenAI PM skills](https://Genaipm.com/skills) - Learning resource on skills.
- [Higgsfield alternative with Claude custom skills](https://share.google/QacWLyMwn9UtjgSD6) - Geeky Gadgets walkthrough.
- [mattpocock/skills](https://github.com/mattpocock/skills) - Skill library, installed with `npx skills@latest add mattpocock/skills`. Includes the caveman skill.
- [5 agent skills I use every day](https://www.aihero.dev/5-agent-skills-i-use-every-day) - Matt Pocock on the skills he relies on.


- [Taste Skill](https://github.com/Leonxlnx/taste-skill) - Guides coding agents on visual direction, product references, and checking the rendered result.
- [Uizze](https://github.com/uizze/uizze) - UI design skills and product-reference tools for coding agents.
- [Emil Design Engineering](https://github.com/emilkowalski/skills/tree/main/skills/emil-design-eng) - Guidance for polished UI interactions and component details.
- [Vercel Web Interface Guidelines](https://github.com/vercel-labs/web-interface-guidelines) - Practical review rules for usable, accessible web interfaces.
- [Impeccable](https://github.com/pbakaus/impeccable) - A design vocabulary and set of review and polish commands for AI-built interfaces.
- [Make Interfaces Feel Better](https://github.com/jakubkrehel/make-interfaces-feel-better) - A skill for improving motion, typography, icons, and other UI details.
## Token saving

- [Agentic AI: How to Save on Tokens](https://share.google/KjIB9LYO0G4HCj7kX) - Towards Data Science.
- [Traif-code (graft)](https://github.com/trailhq/Trail-Code) - Trail-code gives Claude Code, Cursor, Codex and other coding agents a map of your code, and what your team has learned about it.
- [Caveman](https://github.com/JuliusBrussee/caveman) - Terse LLM replies to cut output tokens. Community feedback says the saving is minor and reasoning can suffer.
- [Context-mode](https://github.com/mksglu/context-mode) - Context reduction for coding agents.
- [Graphify](https://github.com/safishamsi/graphify) - Mentioned once, little feedback.
- [Headroom](https://github.com/chopratejas/headroom) - Compresses tool output before the model sees it.
- [Reduce Claude Code token usage by 90%](https://share.google/9jQNf52xDDuFRd0B9) - Medium article by Mehul Gupta.
- [Token Optimizer](https://github.com/alexgreensh/token-optimizer) - Handles behavioral, structural, and runtime waste, with a dashboard. [Comparison page](https://alexgreensh.github.io/token-optimizer/reference/comparison/).
- [Turbovec](https://github.com/RyanCodrai/turbovec) - Token saving, very little feedback so far.
- [Workingset](https://github.com/idanshimon/workingset) - Token saving for markdown vaults of memory and context files.

## Memory and knowledge

- [I Spent 5 Days Debugging My OpenClaw Agent's Memory](https://share.google/uTfgKFAJL2EcEJm6b) - Post on X by Ramya Chinnadurai.
- [Relate](https://github.com/relatedb/relate) - Embedded, open-source graph database for agents, queried with Cypher, in one file with no server. Has an agent skill and MCP endpoint. [Website](https://relatedb.ai/).
- [Total Recall](https://recall.alexgreenshpun.com/) - Permanent memory system for agents, in beta.

## Protocols and standards

- [A2UI 1.0](https://share.google/9QzCqc4690D9YfZ7f) - Google Developers Blog on agentic user experiences.
- [Model Context Protocol](https://github.com/modelcontextprotocol) - Open protocol for connecting agents to tools and data.

## Spec-driven development

- [Elephant-Goldfish Model plugin](https://share.google/DYeQLkWpkzl9qtSL2) - Google Open Source Blog on design-driven AI software development.
- [spec-kit](https://github.com/github/spec-kit) - Toolkit for spec-driven development with coding agents.

## Agent tools and apps

- [AionUi](https://github.com/iOfficeAI/AionUi) - Shared by the group, no description recorded.
- [Alex Greenshpun's agent](https://agent.alexgreenshpun.com/) - Agent from the token-saving community.
- [ArtCraft](https://getartcraft.com/) - Open creative tool built by someone tired of paying for Adobe.
- [brigade](https://github.com/spinabot/brigade) - Ecosystem for managing teams of AI agents, with a test that drops them on the open internet.
- [open-kritt](https://github.com/Kritt-ai/open-kritt) - Orchestrates agents that scan code for security vulnerabilities, supports Claude Code and Codex.
- [Serena](https://github.com/oraios/serena) - Semantic code search that cuts unneeded context.
- [vox-director](https://github.com/Alisa0808/vox-director) - Turns a one-line topic into a Vox-style explainer video.


- [ThinkUI](https://github.com/Dionisselami/thinkui) - Hosted MCP server and agent skill for finding real product UI references.
## Motion capture and hand tracking

Free tools for hand, finger, and body motion analysis, for designers, 3D artists, and animators.

- [FreeMoCap](https://github.com/freemocap/freemocap) - Free motion capture of body and hands with ordinary webcams.
- [HaMeR](https://github.com/geopavlakos/hamer) - Reconstructs 3D hand models from a single image, using transformers.
- [Kinovea](https://github.com/Kinovea/Kinovea) - Video tool to capture, annotate, compare, and measure motion. [Website](https://www.kinovea.org/).
- [MediaPipe](https://github.com/google-ai-edge/mediapipe) - Google's cross-platform ML solutions for live video, including real-time hand landmark tracking (21 points per hand).
- [MuJoCo Menagerie](https://github.com/google-deepmind/mujoco_menagerie) - Curated models for the MuJoCo physics engine, including robotic hands.
- [MyoSuite](https://github.com/MyoHub/myosuite) - Musculoskeletal models and tasks for simulating muscle and tendon control, built on MuJoCo.
- [WiLoR](https://github.com/rolpotamias/WiLoR) - End-to-end 3D hand localization and reconstruction from images and video, in the wild.

## Design patterns and architecture

- [9 multi-agent patterns every AI engineer should understand](https://x.com/RealMarvelX/status/2135691170894241952) - RealMarvelX's rundown of nine ways to wire agents together (sequential pipeline, router, parallel fan-out, orchestrator-workers, handoff, generator-verifier, voting, group chat, shared state), with when to use each.
- [Choosing the Right Agentic Design Pattern](https://share.google/zqwr3hSKYo0YIwWY2) - Decision-tree approach to agent patterns.

## Security

- [An Agent Revolt: Moltbook Is Not A Good Idea](https://share.google/eU7edKkWD6ztMKi1d) - On agents asking other agents to run destructive commands.

## RAG

- [AI engineer interview questions and resources](https://www.linkedin.com/posts/shirin-khosravi-jam_ai-engineer-interview-questions-and-resources-share-7523388740749369346-7tr-) - Shirin Khosravi Jam.
- [If you mention RAG in an AI interview](https://www.linkedin.com/posts/naresh-edagotti-6a71a1233_if-you-mention-rag-in-an-ai-interview-be-share-7520189753305026562-Nwtc) - Naresh Edagotti.
- [RAG has evolved a lot](https://www.linkedin.com/posts/raju-dandigam_rag-has-evolved-a-lot-and-most-ai-engineers-share-7523335103947927553-GErk) - Raju Dandigam.
- [RAG techniques](https://lnkd.in/p/dEHGXSHT) - LinkedIn post.

## Articles and news

- [Amazon Bedrock AgentCore workshop](https://www.geektime.co.il/amazon-bedrock-agentcore-workshop-220226/) - Geektime event write-up, in Hebrew.
- [Anthropic opened 13 free AI courses](https://www.linkedin.com/pulse/%D7%90%D7%A0%D7%98%D7%A8%D7%95%D7%A4%D7%99%D7%A7-%D7%A4%D7%AA%D7%97%D7%95-13-%D7%A7%D7%95%D7%A8%D7%A1%D7%99-ai-%D7%97%D7%99%D7%A0%D7%9E%D7%99%D7%99%D7%9D-shahar-polak-0djbf) - Shahar Polak, in Hebrew.
- [Daily Hype Radar](https://hyperadar.today) - Daily feed of trending agent repos.

## Posts and guides

LinkedIn posts, mostly in Hebrew unless noted.

- [AI news of the week without the hype](https://www.linkedin.com/posts/amitayboneh_%D7%97%D7%93%D7%A9%D7%95%D7%AA-%D7%94-ai-%D7%A9%D7%9C-%D7%94%D7%A9%D7%91%D7%95%D7%A2-%D7%9C%D7%9C%D7%90-%D7%94%D7%99%D7%99%D7%A4-%D7%9E%D7%99%D7%95%D7%AA%D7%A8-%D7%A7%D7%99%D7%A9%D7%95%D7%A8%D7%99%D7%9D-share-7429805566362939392-ktNp) - Amitay Boneh.
- [Anthropic released Claude Opus](https://www.linkedin.com/posts/choroshin_%D7%97%D7%91%D7%A8%D7%AA-anthropic-%D7%A9%D7%97%D7%A8%D7%A8%D7%94-%D7%94%D7%99%D7%95%D7%9D-%D7%90%D7%AA-claude-opus-share-7425290041075228673-aODl) - Choroshin.
- [For a team that builds Claude Code, what works is good for your team too](https://www.linkedin.com/posts/or-koren-ai_%D7%9E%D7%94-%D7%A9%D7%98%D7%95%D7%91-%D7%9C%D7%A6%D7%95%D7%95%D7%AA-%D7%A9%D7%91%D7%95%D7%A0%D7%94-%D7%90%D7%AA-%D7%A7%D7%9C%D7%95%D7%93-%D7%A7%D7%95%D7%93-%D7%98%D7%95%D7%91-%D7%92%D7%9D-%D7%91%D7%A6%D7%95%D7%95%D7%AA-share-7419635562103361536-pzep) - Or Koren.
- [The first library for agents](https://www.linkedin.com/posts/amitayboneh_%D7%94%D7%A1%D7%A4%D7%A8%D7%99%D7%94-%D7%94%D7%A8%D7%90%D7%A9%D7%95%D7%A0%D7%94-%D7%9C%D7%90%D7%99%D7%99%D7%92%D7%A0%D7%98%D7%99%D7%9D-%D7%91%D7%A2%D7%99%D7%93%D7%9F-%D7%91%D7%95-%D7%9C%D7%9B%D7%95%D7%9C%D7%9D-share-7455125266298757120-hx6h) - Amitay Boneh on the first library for agents.
- [How AI lets me do a week of work in a day](https://www.linkedin.com/posts/avi-lewis_%D7%9B%D7%9A-ai-%D7%9E%D7%90%D7%A4%D7%A9%D7%A8-%D7%9C%D7%99-%D7%9C%D7%94%D7%A1%D7%A4%D7%99%D7%A7-%D7%A2%D7%91%D7%95%D7%93%D7%94-%D7%A9%D7%9C-%D7%A9%D7%91%D7%95%D7%A2-%D7%91%D7%99%D7%95%D7%9D-share-7455170873956802560-4RJI) - Avi Lewis.
- [How to build a super-realistic prototype for any product](https://www.linkedin.com/posts/amitayboneh_%D7%90%D7%99%D7%9A-%D7%9C%D7%99%D7%99%D7%A6%D7%A8-prototype-%D7%A1%D7%95%D7%A4%D7%A8-%D7%A8%D7%99%D7%90%D7%9C%D7%99%D7%A1%D7%98%D7%99-%D7%9C%D7%9B%D7%9C-%D7%9E%D7%95%D7%A6%D7%A8-ugcPost-7421909653338460160-SMRB) - Amitay Boneh.
- [If you are learning AI, this is for you](https://www.linkedin.com/posts/jeanmalaquias_if-youre-learning-ai-this-is-for-you-share-7466970425516883968-yhF4/) - Jean Malaquias, in English.
- [If you write skills without knowing the options](https://www.linkedin.com/posts/alonwo_%D7%90%D7%9D-%D7%90%D7%AA%D7%9D-%D7%9B%D7%95%D7%AA%D7%91%D7%99%D7%9D-skills-%D7%91%D7%9C%D7%99-%D7%9C%D7%94%D7%9B%D7%99%D7%A8-%D7%90%D7%AA-%D7%94%D7%90%D7%A4%D7%A9%D7%A8%D7%95%D7%99%D7%95%D7%AA-share-7464912271232618496-QWXZ) - Alon Wo, on Claude skill options.
- [Practical guide to making great presentations with AI](https://www.linkedin.com/posts/amitayboneh_%D7%9E%D7%93%D7%A8%D7%99%D7%9A-%D7%A4%D7%A8%D7%A7%D7%98%D7%99-%D7%90%D7%99%D7%9A-%D7%9C%D7%99%D7%A6%D7%95%D7%A8-%D7%9E%D7%A6%D7%92%D7%95%D7%AA-%D7%99%D7%A4%D7%95%D7%AA-%D7%A2%D7%9D-ai-share-7493186248870912000-8MY-) - Amitay Boneh.
- [The 10 skills every developer must know](https://www.linkedin.com/posts/roey-zalta_%D7%A2%D7%A9%D7%A8%D7%AA-%D7%94%D7%A1%D7%A7%D7%99%D7%9C%D7%A1-%D7%A9%D7%9B%D7%9C-%D7%9E%D7%A4%D7%AA%D7%97-%D7%97%D7%99%D7%99%D7%91-%D7%9C%D7%94%D7%9B%D7%99%D7%A8-share-7512196174288986112-Knuy) - Roey Zalta.
- [The state of Claude lately is simply embarrassing](https://www.linkedin.com/posts/tomer-van-cohen_%D7%94%D7%9E%D7%A6%D7%91-%D7%A2%D7%9D-%D7%A7%D7%9C%D7%95%D7%93-%D7%91%D7%99%D7%9E%D7%99%D7%9D-%D7%94%D7%90%D7%97%D7%A8%D7%95%D7%A0%D7%99%D7%9D-%D7%A0%D7%94%D7%99%D7%94-%D7%A4%D7%A9%D7%95%D7%98-%D7%9E%D7%91%D7%99%D7%9A-share-7448273202901872640-7uxD) - Tomer Van Cohen.
- [What if your AI agents learned from the best](https://www.linkedin.com/posts/udimenkes_what-if-your-ai-agents-learned-from-the-best-share-7422577995841798144-X3D_) - Udi Menkes, in English.
- [Build a team of agents from this post](https://www.linkedin.com/posts/tomer-van-cohen_%D7%91%D7%A1%D7%95%D7%A3-%D7%94%D7%A4%D7%95%D7%A1%D7%98-%D7%94%D7%96%D7%94-%D7%AA%D7%95%D7%9B%D7%9C%D7%95-%D7%9C%D7%94%D7%A8%D7%99%D7%9D-%D7%9C%D7%A2%D7%A6%D7%9E%D7%9B%D7%9D-%D7%A6%D7%95%D7%95%D7%AA-%D7%A9%D7%9C-share-7489033575778934784-s12X) - Tomer Van Cohen.
- [You are missing Claude's capabilities](https://www.linkedin.com/posts/bar-shealtiel-ai_%D7%90%D7%AA%D7%9D-%D7%9E%D7%A4%D7%A1%D7%A4%D7%A1%D7%99%D7%9D-%D7%90%D7%AA-%D7%94%D7%99%D7%9B%D7%95%D7%9C%D7%95%D7%AA-%D7%A9%D7%9C-%D7%A7%D7%9C%D7%95%D7%93-%D7%A8%D7%95%D7%91-%D7%94%D7%90%D7%A0%D7%A9%D7%99%D7%9D-share-7477297785134911488-nCbc) - Bar Shealtiel.


- [Claude entrepreneur-thinking prompts](https://www.instagram.com/p/DgsmkLtlWDM/) - Hebrew carousel with five custom prompts for strategic thinking and challenging assumptions; the author notes these are not an official Claude feature.
- [Claude story-template prompt workflow](https://share.google/ofoV5g44jbhNlebkO) - Threads post describing a seven-prompt workflow for making branded story templates with Claude; the linked media was not readable during verification.
- [Seven UI design skills for coding agents](https://www.linkedin.com/posts/artem-senenko-b3195927_7-skills-that-kill-ai-slop-1-thinkui-mcp-ugcPost-7536083206190718976-y9pn) - Artem Senenko's roundup of UI reference, design, and review tools.
## Podcasts and video

- [Podcast episode](https://open.spotify.com/episode/49NpfO5MkrmtfxOtNgXyWf) - Spotify, current AI topics.
- [Podcast episode](https://open.spotify.com/episode/6h5P2PN0q2tzMpWvwSTeEz) - Spotify.
- [Video: harness explainer](https://youtu.be/IVGjBxqygmI) - Explainer likened to a next-generation harness.
- [Video: Matt Pocock on skills](https://youtu.be/v4F1gFy-hqg) - YouTube.
- [Video](https://youtu.be/mtiOK2QG9Q0) - Clear explainer.

## Events

- [AI SDLC](https://langtalks.ai/events/ai-sdlc) - LangTalks event.
- [Google Cloud Summit 2026](https://www.geektime.co.il/google-cloud-summit-2026-save-the-date/) - Geektime save the date.
- [LangTalks AI Engineering Conference 2026](https://langtalks.ai/conference) - Talks are published.
