<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Cursor AI - Agents &amp; Skills Repositories for Developers</h1>
<p>A focused guide to the most useful GitHub repositories for Cursor AI users, covering rules, agent skills, skill managers, and cross-tool skill collections. Ordered by practical value and star count.</p>
<hr>
<h2>🏆 Must-Have — Rules &amp; Configuration</h2>
<h3>1. <a href="https://github.com/PatrickJS/awesome-cursorrules">PatrickJS/awesome-cursorrules</a></h3>
<p><strong>⭐ 38.5k | 🍴 3.3k</strong></p>
<p>The go-to curated collection of <code>.cursorrules</code> (now <code>.mdc</code>) files for Cursor AI. Covers 160+ technology-specific rule files across every major stack — React, Next.js, TypeScript, Python, FastAPI, Rust, Vue, Svelte, Flutter, Android, iOS, and more. Each file teaches Cursor the conventions, patterns, and best practices for that specific stack. If you work with Cursor, start here before writing any rules from scratch.</p>
<hr>
<h2>🤖 Skills Infrastructure — Make Cursor an Orchestrator</h2>
<h3>2. <a href="https://github.com/chrisboden/cursor-skills">chrisboden/cursor-skills</a></h3>
<p>A starter template that ports the Claude Code skills pattern directly into Cursor via an MCP server. The key innovation: it sets Cursor to <strong>Orchestrator mode by default</strong>, meaning the agent delegates to specialized skills rather than solving everything with general knowledge. Ships with 4 MCP tools — <code>list_skills</code>, <code>invoke_skill</code>, <code>find_skill</code>, and <code>import_skill</code> — so the agent can discover and install new skills from any GitHub repo on demand. Also includes a <code>skill-creator</code> skill that builds new skills automatically. The closest thing to Claude Code's skill system running natively inside Cursor.</p>
<hr>
<h2>📦 Massive Skill Collections (Cross-Tool, Work in Cursor)</h2>
<p>All repos in this section use the universal <code>SKILL.md</code> format and install into <code>.cursor/skills/</code> with one command.</p>
<h3>3. <a href="https://github.com/sickn33/antigravity-awesome-skills">sickn33/antigravity-awesome-skills</a></h3>
<p><strong>⭐ 23.8k | 🍴 4.1k</strong></p>
<p>The ultimate collection of 1,272+ agentic skills for Claude Code, Antigravity, and Cursor — battle-tested and high-performance, including official skills from Anthropic and Vercel. Install via <code>npx antigravity-awesome-skills</code> and pick a starter pack for your role: Web Dev → Web Wizard, Security → Security Engineer, General → Essentials. Covers planning, coding, debugging, testing, security review, infrastructure, DevOps, and product thinking. Ships with an interactive web app for browsing and a catalog with auto-categorization.</p>
<pre><code class="language-bash"># Install to Cursor
npx antigravity-awesome-skills --path ~/.cursor/skills
</code></pre>
<hr>
<h3>4. <a href="https://github.com/ComposioHQ/awesome-claude-skills">ComposioHQ/awesome-claude-skills</a></h3>
<p><strong>⭐ 41.8k | 🍴 4.2k</strong></p>
<p>A curated list of awesome Claude Skills, resources, and tools for customizing Claude AI workflows, including pre-built workflow skills for 78 SaaS apps via Rube MCP (Composio). The standout feature is the <code>connect-apps</code> plugin that lets your agent actually <em>do things</em> — send emails, create GitHub issues, post to Slack — across 500+ apps using Composio. Also includes document skills (docx, pdf, pptx, xlsx), AWS, D3.js, security (ffuf, OWASP), and more. Works with Cursor, Claude Code, Codex, and Gemini CLI.</p>
<hr>
<h3>5. <a href="https://github.com/VoltAgent/awesome-agent-skills">VoltAgent/awesome-agent-skills</a></h3>
<p><strong>⭐ 11.2k</strong></p>
<p>Claude Code Skills and 500+ agent skills from official dev teams and the community, compatible with Codex, Antigravity, Gemini CLI, Cursor, and others. Uniquely valuable because it aggregates <strong>official skills from first-party sources</strong> — Anthropic, Supabase, Stripe, Google Gemini, Microsoft, Vercel Labs, and OpenAI — in one place. Also includes gems from the community like Playwright E2E testing, Three.js, App Store Connect CLI, and a startup skills collection.</p>
<hr>
<h3>6. <a href="https://github.com/callstackincubator/agent-skills">callstackincubator/agent-skills</a></h3>
<p>A collection of agent-optimized React Native skills for AI coding assistants. Built by the team behind React Native Paper and other core RN libraries. Covers navigation, styling, platform-specific patterns, Expo, testing, and accessibility — all optimized for the agent context. A must-have if you do any React Native development with Cursor.</p>
<pre><code class="language-bash"># Project-level
git clone https://github.com/callstackincubator/agent-skills.git .cursor/skills/agent-skills

# Global (all projects)
git clone https://github.com/callstackincubator/agent-skills.git ~/.cursor/skills/agent-skills
</code></pre>
<hr>
<h2>🛠️ Skill Package Managers</h2>
<h3>7. <a href="https://github.com/skillcreatorai/Ai-Agent-Skills">MoizIbnYousaf/Ai-Agent-Skills (skillcreatorai)</a></h3>
<p>A "Homebrew for AI Agent Skills" that installs skills to Claude Code, Cursor, Codex, Amp, VS Code, Copilot, Gemini CLI, Goose, Letta, Kilo Code, and OpenCode simultaneously with one command. Think <code>brew install</code> but for agent capabilities. You can also install from any GitHub repo or local path. The interactive TUI browser lets you explore and filter the curated catalog before installing.</p>
<pre><code class="language-bash">npx ai-agent-skills install frontend-design           # to ALL agents
npx ai-agent-skills install frontend-design --agent cursor  # Cursor only
npx ai-agent-skills browse                            # interactive TUI
npx ai-agent-skills install anthropics/skills         # from any GitHub repo
</code></pre>
<hr>
<h3>8. <a href="https://github.com/lbb00/ai-rules-sync">lbb00/ai-rules-sync</a></h3>
<p>A tool to synchronize, manage, and share your AI agent rules across projects and teams — stopping the endless copying of <code>.mdc</code> files around. Manages rules in Git repositories and syncs them via symbolic links. Supports Cursor, Copilot, Claude Code, OpenCode, Trae, Codex, Gemini CLI, Warp, and more with a single workflow. A single source of truth: edit once, update all projects. Essential for teams who want consistent Cursor rules across every repo without manual copying.</p>
<pre><code class="language-bash">ais cursor add react -t https://github.com/your-org/rules-repo.git
ais install         # restore all rules from config on a new machine
</code></pre>
<hr>
<h2>🔥 Honorable Mentions</h2>

Repo | Stars | What It Is
-- | -- | --
aashari/cursor-ai-prompting-rules | Gist | Disciplined evidence-first prompting framework. Turns Cursor into an Autonomous Principal Engineer with a 3-part system: Doctrine, Playbooks, and Directives
araguaci/cursor-skills | — | Best practices and guidelines for Cursor IDE across PHP, Python, Node.js, and API development
jediahkatz/capture-skill | Gist | A single skill that captures what you learn in a Cursor conversation and saves it as a reusable skill for next time


<p>Unlike Rules which are always included, Skills are loaded dynamically when the agent decides they're relevant. This keeps your context window clean while giving the agent access to specialized capabilities.</p>
<hr>
<p><em>Star counts as of March 2026.</em></p></body></html><!--EndFragment-->
</body>
</html># Cursor AI — Agents & Skills Repositories for Developers

