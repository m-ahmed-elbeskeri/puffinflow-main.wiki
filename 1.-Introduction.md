<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Puffinflow Agent Framework</h1>
<p><strong>A lightweight Python framework for orchestrating AI agents and data workflows with deterministic, resource-aware execution built for today's AI-first engineering teams.</strong></p>
<h2>What is Puffinflow?</h2>
<p>Puffinflow is inspired by Airflow-style DAGs but designed specifically for modern LLM stacks. Think of it as <strong>Airflow-style wiring for async functions</strong>—but trimmed down to what you actually need when you're juggling OpenAI calls, scraping, vector-store writes, or any other I/O-heavy jobs.</p>
<p>If you've ever tried to stitch together a handful of OpenAI calls, a scraping routine, a vector-store write, and a Slack notification—all while tip-toeing around async race conditions—you already know why Puffinflow exists.</p>
<p>Whether you're orchestrating OpenAI calls, vector-store pipelines, or long-running autonomous agents, Puffinflow provides the scaffolding so you can focus on domain logic.</p>
<h2>Why Another Workflow Tool?</h2>

Your Headache | How Puffinflow Helps
-- | --
Async spaghetti – callback hell, tangled asyncio tasks | Register tiny, focused states; Puffinflow's scheduler runs them safely and in order
Global variables & race-conditions | A built-in, type-locked Context lets every step pass data without the foot-guns
"Rate limit exceeded" from day-one | Opt-in rate-limit helpers keep you under OpenAI or vendor quotas—without manual back-off logic
Cloud pre-emptions wiping work | One-liner checkpoints freeze progress so you can resume exactly where you left off


<h2>When to Choose Puffinflow</h2>
<p>✅ <strong>Perfect for:</strong></p>
<ul>
<li>Orchestrating multi-step LLM chains with tight token budgets and API quotas</li>
<li>Running hundreds of concurrent autonomous agents that coordinate through shared resources</li>
<li>Needing exact resumption after interruption (cloud pre-emptible nodes, CI jobs)</li>
<li>Requiring typed shared memory to avoid prompt-format drift between states</li>
</ul>
<p>✅ <strong>Great for:</strong></p>
<ul>
<li>Complex agent workflows with dependencies and coordination</li>
<li>Resource-constrained environments needing quota management</li>
<li>Teams that want Airflow-like orchestration without the operational overhead</li>
<li>Projects requiring deterministic, reproducible execution</li>
</ul>
<hr>
<p>Ready to tame your async chaos? Let's dive in! 🐧</p></body></html><!--EndFragment-->
</body>
</html><html>
<body>
<!--StartFragment--><html><head></head><body><h1>Puffinflow Agent Framework</h1>
<p><strong>A lightweight Python framework for orchestrating AI agents and data workflows with deterministic, resource-aware execution built for today's AI-first engineering teams.</strong></p>
<h2>What is Puffinflow?</h2>
<p>Puffinflow is inspired by Airflow-style DAGs but designed specifically for modern LLM stacks. Think of it as <strong>Airflow-style wiring for async functions</strong>—but trimmed down to what you actually need when you're juggling OpenAI calls, scraping, vector-store writes, or any other I/O-heavy jobs.</p>
<p>If you've ever tried to stitch together a handful of OpenAI calls, a scraping routine, a vector-store write, and a Slack notification—all while tip-toeing around async race conditions—you already know why Puffinflow exists.</p>
<p>Whether you're orchestrating OpenAI calls, vector-store pipelines, or long-running autonomous agents, Puffinflow provides the scaffolding so you can focus on domain logic.</p>
<h2>Why Another Workflow Tool?</h2>

Your Headache | How Puffinflow Helps
-- | --
Async spaghetti – callback hell, tangled asyncio tasks | Register tiny, focused states; Puffinflow's scheduler runs them safely and in order
Global variables & race-conditions | A built-in, type-locked Context lets every step pass data without the foot-guns
"Rate limit exceeded" from day-one | Opt-in rate-limit helpers keep you under OpenAI or vendor quotas—without manual back-off logic
Cloud pre-emptions wiping work | One-liner checkpoints freeze progress so you can resume exactly where you left off


<h2>When to Choose Puffinflow</h2>
<p>✅ <strong>Perfect for:</strong></p>
<ul>
<li>Orchestrating multi-step LLM chains with tight token budgets and API quotas</li>
<li>Running hundreds of concurrent autonomous agents that coordinate through shared resources</li>
<li>Needing exact resumption after interruption (cloud pre-emptible nodes, CI jobs)</li>
<li>Requiring typed shared memory to avoid prompt-format drift between states</li>
</ul>
<p>✅ <strong>Great for:</strong></p>
<ul>
<li>Complex agent workflows with dependencies and coordination</li>
<li>Resource-constrained environments needing quota management</li>
<li>Teams that want Airflow-like orchestration without the operational overhead</li>
<li>Projects requiring deterministic, reproducible execution</li>
</ul>
<hr>

</body>
</html>