# Content Pieces for chantastic (Michael Chan)

## 1. Blog Post: "From React Patterns to AI Agent Patterns"

**Estimated reading time: 7 minutes**

I've been building React apps for over a decade. I've seen every pattern, every anti-pattern, and every "this changes everything" moment in the ecosystem.

Now I'm building AI agents. And honestly? It feels like 2014 all over again.

### The Pattern Recognition Problem

When I started with React, I didn't know what I was looking at. JSX looked wrong. Components seemed like overkill. "Why can't I just use jQuery?"

With AI agents, I'm having the same feeling. LLMs, prompts, context windows, tool calling—it's a new vocabulary for familiar problems.

But here's what I've learned: **Every new paradigm is just old patterns in new clothes.**

### Pattern 1: Composition Over Configuration

**React:**
```jsx
function UserProfile({ user }) {
  return (
    <Card>
      <Avatar src={user.avatar} />
      <UserInfo name={user.name} bio={user.bio} />
      <ActionButtons userId={user.id} />
    </Card>
  );
}
```

Small, composable pieces. Each does one thing. You build complexity by combining simplicity.

**AI Agents:**
```javascript
const agent = new Agent({
  name: "customer-support",
  tools: [
    searchKnowledgeBase,
    escalateToHuman,
    createTicket
  ],
  systemPrompt: basePrompt
});
```

Same idea. Small, focused agents with specific tools. Complexity emerges from composition, not from one massive prompt.

I spent my first month trying to build one "smart" agent that did everything. It was like building a 2000-line React component. It sucked.

The breakthrough was the same one I had with React: **break it down.**

### Pattern 2: Props Down, Events Up

**React:**
```jsx
function TodoApp() {
  const [todos, setTodos] = useState([]);

  return (
    <TodoList
      todos={todos}
      onToggle={(id) => toggleTodo(id)}
      onDelete={(id) => deleteTodo(id)}
    />
  );
}
```

Parent owns state. Children receive data and emit events.

**AI Agents:**
```javascript
const orchestrator = new Agent({
  onToolCall: async (tool, args) => {
    // Orchestrator decides what to do with results
    const result = await executeTool(tool, args);
    return processResult(result);
  }
});
```

The orchestrator (parent) manages state and coordination. Individual tools (children) receive inputs and return outputs. They don't know about each other.

I tried to make my tools "smart" at first. They called other tools, made decisions, kept state. It was impossible to debug.

**Dumb tools, smart orchestration.** Just like dumb components with smart containers.

### Pattern 3: Unidirectional Data Flow

**React:**
```jsx
State → Render → User Action → State Update → Re-render
```

One direction. Predictable. Debuggable.

**AI Agents:**
```javascript
User Input → Agent → Tool Selection → Tool Execution →
Response Generation → User Output
```

Same flow. No mysterious bidirectional bindings. No hidden state mutations.

When my agents started "thinking in circles" (agent calls tool, tool calls another agent, that agent calls first agent), I knew I'd violated this pattern.

The fix? Same as React: **lift state up.** One orchestrator. Clear flow.

### Pattern 4: Declarative Over Imperative

**React:**
```jsx
// Declarative: describe what you want
function SearchResults({ query }) {
  const results = useSearch(query);
  return results.length ? <ResultList items={results} /> : <EmptyState />;
}
```

**AI Agents:**
```javascript
// Declarative: describe the agent's capabilities
const agent = new Agent({
  name: "search-assistant",
  description: "Helps users find information in the knowledge base",
  tools: [semanticSearch, filterResults, summarize],
  capabilities: [
    "Search across documentation",
    "Filter by date, author, or topic",
    "Summarize long documents"
  ]
});
```

I don't tell the agent exactly how to help users. I describe what it can do and let it figure out the how.

This was hard to trust at first. I wanted to write imperative logic: "If user asks X, do Y, then Z."

But that's like building UIs with jQuery. It breaks down fast.

### Pattern 5: Error Boundaries

**React:**
```jsx
<ErrorBoundary fallback={<ErrorMessage />}>
  <SuspiciousComponent />
</ErrorBoundary>
```

Components fail. You need boundaries to contain the damage.

**AI Agents:**
```javascript
const agent = new Agent({
  tools: [riskyTool],
  onError: async (error, context) => {
    if (error.type === 'rate_limit') {
      return await fallbackStrategy(context);
    }
    return gracefulFailure(error);
  },
  maxRetries: 3,
  timeout: 30000
});
```

LLMs fail. APIs time out. Tools return garbage. You need error boundaries.

I learned this the hard way when my demo agent crashed during a presentation because OpenAI had a hiccup. No fallback. No retry logic. Just a 500 error.

**Now every agent has error boundaries.** Just like every React app should.

### Pattern 6: Context (Use Sparingly)

**React:**
```jsx
// Use context for truly global stuff
<ThemeContext.Provider value={theme}>
  <App />
</ThemeContext.Provider>
```

Context is powerful. That's why you should be careful with it.

**AI Agents:**
```javascript
// Global context for all agents
const systemContext = {
  user: currentUser,
  session: sessionData,
  environment: "production"
};

// Each agent gets minimal context
const agent = new Agent({
  globalContext: systemContext,
  localContext: { conversationHistory: [] }
});
```

Context in AI = the information you inject into prompts. It's your token budget. Use it wisely.

I spent weeks debugging why my agents were getting dumb. Turns out I was injecting so much "helpful context" that the actual task got lost in the noise.

**Less context, clearer focus.** Just like React.

### What This Means

I'm not saying AI agents ARE React components. I'm saying **pattern recognition is transferable.**

The problems change. The patterns don't.

- Composition over monoliths
- Clear data flow
- Declarative interfaces
- Error handling
- Judicious use of context

These aren't React patterns. They're software engineering patterns that React taught me to recognize.

### The Learning Curve Is Shorter Than You Think

If you know React, you know more about building AI agents than you think.

You understand:
- Component boundaries (agent boundaries)
- Props and callbacks (tools and responses)
- State management (conversation state)
- Side effects (tool execution)
- Performance optimization (token management)

The syntax is different. The primitives are different. The patterns are the same.

### What I'm Building Next

I'm working on a pattern library for AI agents. Think of it like the early days of React when we were all sharing component patterns.

We need that for AI agents. Not another framework. Just patterns.

- How to structure multi-agent systems
- When to use orchestration vs. autonomous agents
- Error handling patterns
- Testing patterns (this is hard)
- Token optimization patterns

If you're interested, I'm documenting everything at [chantastic.org/ai-patterns](https://chantastic.org/ai-patterns).

### The Real Lesson

Every time I learn something new, I think "this is completely different."

But it never is. It's always patterns I already know, wearing different clothes.

React taught me to see patterns. AI agents are teaching me that the patterns were never about React.

They were about building software that humans can understand and maintain.

That's the pattern that matters.

---

**What patterns have you noticed in AI agent development? Drop a comment or hit me up on [Twitter/X @chantastic](https://twitter.com/chantastic).**

---

## 2. Twitter/X Thread: "10 Things React Taught Me About Building AI Agents"

**Tweet 1:**
I've been building AI agents for 6 months.

Turns out, React taught me everything I needed to know.

10 things React taught me about building AI agents (thread):

**Tweet 2:**
1. COMPOSITION OVER CONFIGURATION

React: Small components that combine
AI Agents: Small tools that compose

I tried building one "smart" agent. It was a mess.

Breaking it into focused agents changed everything.

Same lesson, different domain.

**Tweet 3:**
2. PROPS DOWN, EVENTS UP

React: Parent owns state, children emit events
AI Agents: Orchestrator manages state, tools return results

When my tools started calling each other, debugging became impossible.

Unidirectional flow fixed it instantly.

**Tweet 4:**
3. DECLARATIVE > IMPERATIVE

React: Describe what you want, not how to get it
AI Agents: Describe capabilities, not step-by-step logic

Stop writing "if user says X, do Y" prompts.

Describe what the agent CAN do. Let it figure out the HOW.

**Tweet 5:**
4. CONTEXT (USE SPARINGLY)

React: Only for truly global stuff
AI Agents: Only for truly necessary information

I was injecting everything into context "to be helpful."

My agents got dumb. Too much noise.

Less context = clearer focus.

**Tweet 6:**
5. ERROR BOUNDARIES EVERYWHERE

React: Components fail, contain the damage
AI Agents: LLMs fail, APIs timeout, tools error out

My demo crashed when OpenAI hiccuped. No fallback.

Now every agent has error boundaries. Every tool has timeouts. Every call has retries.

**Tweet 7:**
6. SINGLE RESPONSIBILITY

React: Each component does one thing well
AI Agents: Each tool does one thing well

My first "search" tool could search, filter, sort, and summarize.

Debugging was hell.

Now I have searchTool, filterTool, sortTool, summarizeTool.

Simple. Composable. Debuggable.

**Tweet 8:**
7. LIFT STATE UP

React: When components need shared state, lift it
AI Agents: When agents need coordination, use an orchestrator

Don't make agents coordinate with each other.

Make them coordinate through a parent.

Clear hierarchy. Clear flow.

**Tweet 9:**
8. PERFORMANCE MATTERS

React: Optimize renders, avoid unnecessary work
AI Agents: Optimize tokens, avoid unnecessary context

Every token costs money and time.

React taught me to profile and optimize.
AI agents need the same discipline.

Measure everything.

**Tweet 10:**
9. SEPARATION OF CONCERNS

React: Logic, presentation, state management
AI Agents: Prompts, tools, orchestration

When everything lived in one massive prompt, changes broke everything.

Separate concerns = independent changes.

Basic software engineering. React made it obvious.

**Tweet 11:**
10. DEVELOPER EXPERIENCE MATTERS

React: Good DX = better apps
AI Agents: Good DX = better agents

If it's hard to debug, you won't debug it.
If it's hard to test, you won't test it.
If it's hard to understand, you won't maintain it.

Build agents like you build components: for humans to understand.

**Tweet 12:**
The syntax is different. The APIs are different. The primitives are different.

But the patterns? The patterns are the same.

React didn't teach me React. It taught me to recognize patterns.

Now I see them everywhere.

What patterns have you noticed in AI development?

---

## 3. YouTube Video Script: "I Built My First AI Agent (And Here's What I Learned)"

**Duration: 12-15 minutes**

### INTRO (0:00-0:45)

**[VISUAL: Michael at desk, slightly chaotic setup visible]**

MICHAEL:
So... I built my first real AI agent. Not a chatbot. Not a wrapper around ChatGPT. A real agent with tools, memory, and the ability to actually do things.

And it was a disaster.

**[VISUAL: Cut to code on screen with obvious bugs, error messages]**

But that disaster taught me more about AI than any tutorial could.

I'm Michael Chan. I've been building React apps for over a decade. And I just spent three months learning to build AI agents from scratch.

This is everything I wish someone had told me on day one.

### PART 1: THE THING I BUILT (0:45-2:30)

**[VISUAL: Screen recording of the agent in action]**

MICHAEL:
I built a "content assistant" agent. The idea was simple: I give it a topic, and it researches, outlines, and writes content for me.

**[VISUAL: Show the workflow diagram]**

It would:
1. Search the web for information
2. Read relevant articles
3. Extract key points
4. Generate an outline
5. Write a draft

Should be easy, right? LLMs are good at this stuff.

**[VISUAL: Cut back to Michael, shaking his head]**

Wrong.

### PART 2: WHAT WENT WRONG (2:30-5:00)

**[VISUAL: Split screen - Michael and code examples]**

MICHAEL:
Mistake #1: I built one massive prompt.

**[VISUAL: Show a ridiculously long prompt on screen]**

Look at this. This is my first prompt. It's like 800 tokens. It tries to explain the entire task, every edge case, every possible scenario.

The agent got confused. It would skip steps. Hallucinate facts. Sometimes it would just... stop.

**[VISUAL: Show example of agent stopping mid-task]**

I thought I needed to be more specific. So I made the prompt longer.

**[VISUAL: Show even longer prompt]**

That made it worse.

**[VISUAL: Cut to Michael]**

Turns out, with LLMs, more instructions ≠ better performance. Sometimes it's just noise.

---

MICHAEL:
Mistake #2: I gave it too many tools at once.

**[VISUAL: Show code with 15+ tools]**

Web search, calculator, calendar, email, database queries, file system access... I thought "more tools = more capable."

Wrong again.

The agent would pick the wrong tool. Or try to use multiple tools when one would work. Or get into loops where it kept calling the same tool over and over.

**[VISUAL: Show logs of the agent in a tool-calling loop]**

It was like watching someone try to use a hammer for everything because they have 20 different hammers.

---

MICHAEL:
Mistake #3: I didn't build error handling.

**[VISUAL: Show error stack traces]**

I assumed LLMs would just... work. Like, they're smart, right?

But APIs fail. Rate limits hit. Tools return unexpected data. And when that happened, my agent just crashed.

**[VISUAL: Show demo of agent crashing during a task]**

I learned this during a demo. Live. With people watching.

Fun times.

### PART 3: THE REBUILDS (5:00-8:30)

**[VISUAL: Time-lapse style cuts showing different versions]**

MICHAEL:
So I rebuilt it. Multiple times. Here's what actually worked.

---

**[VISUAL: Clean code example on screen]**

MICHAEL (VOICEOVER):
Version 2: I broke the massive prompt into smaller, focused prompts.

Instead of one prompt that does everything, I made:
- A researcher prompt (finds information)
- An analyzer prompt (extracts key points)
- A writer prompt (generates content)

**[VISUAL: Show workflow diagram with separate agents]**

Each one has a clear job. Simple instructions. Focused output.

And suddenly... it worked. Not perfectly, but it worked.

---

**[VISUAL: Tool configuration code]**

MICHAEL (VOICEOVER):
Version 3: I reduced the tools.

Instead of 15 tools, I gave each agent only the tools it needed.

Researcher gets: web search, web scrape
Analyzer gets: nothing (just processes text)
Writer gets: nothing (just generates text)

**[VISUAL: Show side-by-side comparison of tool usage]**

The orchestrator decides which agent to use. Each agent is dumb and focused.

Tool confusion: gone.

---

**[VISUAL: Error handling code]**

MICHAEL (VOICEOVER):
Version 4: I added error boundaries.

**[VISUAL: Show try-catch blocks, retry logic, fallbacks]**

Every tool call: wrapped in try-catch
Every API call: has a timeout
Every agent: has a fallback behavior

**[VISUAL: Show graceful error handling in action]**

Now when things fail—and they do fail—the agent doesn't crash. It tries again, uses a fallback, or tells me it can't complete the task.

That last part is important. Sometimes the right answer is "I can't do this."

### PART 4: WHAT I LEARNED (8:30-11:00)

**[VISUAL: Michael back on camera]**

MICHAEL:
Okay, so here's what I actually learned from all this.

---

**[VISUAL: Text on screen: "1. Start Small"]**

MICHAEL:
Lesson 1: Start smaller than you think.

I wanted to build a full content assistant on day one. I should have started with "agent that can search Google."

Then "agent that can search Google and summarize results."

Then build up from there.

With LLMs, you can't big-bang it. You have to iterate.

---

**[VISUAL: Text on screen: "2. Constraints Help"]**

MICHAEL:
Lesson 2: Constraints make agents better.

Fewer tools. Shorter prompts. Specific outputs.

I thought constraints would limit capability. They actually improved it.

A focused agent with 3 tools beats a general agent with 20 tools. Every time.

---

**[VISUAL: Text on screen: "3. Observability Is Everything"]**

MICHAEL:
Lesson 3: You need to see what the agent is thinking.

**[VISUAL: Show logging dashboard with agent thoughts]**

I built a logging system that shows:
- What prompt the agent received
- What tools it tried to call
- What results it got back
- What it decided to do next

Without this, debugging is impossible. With it, I can see exactly where things go wrong.

This was like adding React DevTools to my agent.

---

**[VISUAL: Text on screen: "4. Prompts Are Code"]**

MICHAEL:
Lesson 4: Treat prompts like code.

**[VISUAL: Show prompt version control, testing]**

Version control. Code review. Testing. Documentation.

I have a /prompts directory. Each prompt is a file. Changes are reviewed. Breaking changes get flagged.

If you're not treating prompts like code, you're going to have a bad time.

---

**[VISUAL: Text on screen: "5. It's Just Software"]**

MICHAEL:
Lesson 5: AI agents are just software.

All the normal rules apply:
- Composition over complexity
- Separation of concerns
- Error handling
- Testing
- Documentation

The LLM is just a component. A weird, probabilistic component. But still a component.

Build systems around it the same way you'd build any system.

### OUTRO (11:00-12:30)

**[VISUAL: Michael back on camera]**

MICHAEL:
So, did I build a perfect content assistant? No.

But I built something that works. Something I can debug. Something I can improve.

And I learned that building with AI isn't magic. It's just software engineering with a new primitive.

**[VISUAL: Show the working agent in action]**

If you're a developer thinking about building AI agents, here's my advice:

Start small. Build in public. Embrace the mess. Document everything. And remember: all your existing skills apply.

You know more than you think.

**[VISUAL: Text overlay with links]**

I'm documenting everything I learn at chantastic.org. I'm also building in public on Twitter @chantastic.

If you're on this journey too, let's learn together.

See you in the next one.

**[VISUAL: End screen with subscribe button]**

---

### VISUAL NOTES FOR EDITING:

- Keep cuts quick and energetic
- Show code on screen frequently (not just talking head)
- Use simple graphics for diagrams (nothing fancy)
- Include actual errors and failures (authenticity matters)
- B-roll: hands typing, thinking, frustrated moments
- Color grade: natural, not overproduced
- Music: subtle, upbeat, not distracting
- Captions: yes, for accessibility and retention

---

## 4. Blog Post: "The Frontend Developer's Guide to AI Agents in 2026"

**Estimated reading time: 11 minutes**

If you're a frontend developer, you've felt it. The ground is shifting.

AI isn't coming for your job. But developers who can build with AI are going to eat your lunch.

I've been a React developer for over a decade. In the last six months, I've gone deep on AI agents. And I'm here to tell you: **you're more prepared than you think.**

This is the guide I wish I had. No hype. No fear-mongering. Just a practical path from "I build UIs" to "I build AI-powered applications."

### Part 1: What Even Is an AI Agent?

Let's start with definitions because this space is full of buzzwords.

**Chatbot:** A conversational interface. You talk, it talks back. Think ChatGPT.

**AI Agent:** A system that can take actions on your behalf. It uses tools, makes decisions, and completes tasks.

The difference:
- Chatbot: "Here's a recipe for chocolate cake."
- Agent: "I ordered ingredients from Instacart and preheated your oven to 350°F."

As a frontend dev, you build interfaces. AI agents extend those interfaces with autonomy.

### Part 2: Why Frontend Devs Are Perfectly Positioned

You know what most AI researchers don't? **How to build products people actually use.**

You understand:
- User experience and interaction design
- State management and data flow
- Error handling and edge cases
- Performance and optimization
- Accessibility and usability

These skills matter MORE with AI, not less.

Anyone can call an LLM API. Few people can build an AI-powered experience that doesn't suck.

That's your advantage.

### Part 3: The Mental Model Shift

Here's the biggest hurdle: LLMs are probabilistic, not deterministic.

In traditional frontend development:
```javascript
function add(a, b) {
  return a + b; // Always the same output for the same input
}
```

With LLMs:
```javascript
async function summarize(text) {
  return await llm.complete(prompt); // Different output every time
}
```

This breaks your brain at first. You can't unit test it the same way. You can't guarantee exact outputs.

**But here's the reframe:** You already deal with probabilistic systems. Network requests. User behavior. Third-party APIs.

You know how to build resilient systems around unreliable components. That's exactly what AI agents need.

### Part 4: The Tech Stack (2026 Edition)

Here's what I'm using and why:

**LLM Providers:**
- **OpenAI GPT-4/GPT-4.5** - Still the gold standard for reasoning
- **Anthropic Claude 3.5/Opus 4.5** - Better for long-context tasks, excellent tool use
- **Google Gemini 2.0** - Great for multimodal (text + images + video)

Start with OpenAI or Anthropic. They have the best developer experience.

**Agent Frameworks:**
- **LangChain** - Comprehensive but heavy. Good for complex workflows.
- **LlamaIndex** - Best for RAG (Retrieval Augmented Generation). Great docs.
- **Vercel AI SDK** - If you're already using Next.js. Super clean API.
- **AutoGen** (Microsoft) - For multi-agent systems. Powerful but steep learning curve.

My recommendation: **Start with Vercel AI SDK** if you know React. Otherwise, **LangChain** for flexibility.

**Vector Databases (for memory/context):**
- **Pinecone** - Fully managed, easy to start
- **Weaviate** - Open source, more control
- **pgvector** - If you already use Postgres

Start with Pinecone. Migrate later if you need to.

**Monitoring/Observability:**
- **LangSmith** (from LangChain) - See what your agents are doing
- **Helicone** - LLM observability and caching
- **Weights & Biases** - If you're doing fine-tuning

You NEED observability. LLMs are black boxes. These tools let you see inside.

**Frontend Integration:**
- **Next.js** - Server actions make AI integration clean
- **Remix** - Loaders + actions are perfect for agent workflows
- **SvelteKit** - If you prefer Svelte, same benefits as above

Use a full-stack framework. AI agents need server-side logic. Pure client-side doesn't work well.

### Part 5: Your First AI Agent (Step-by-Step)

Let's build something real: a "code reviewer" agent that reviews PRs and suggests improvements.

**Step 1: Set Up Your Environment**

```bash
npm create next-app@latest ai-code-reviewer
cd ai-code-reviewer
npm install ai @ai-sdk/openai zod
```

**Step 2: Create Your First Tool**

Tools are functions your agent can call. Think of them like API endpoints.

```typescript
// tools/fetch-pr.ts
import { z } from 'zod';

export const fetchPRTool = {
  name: 'fetch_pull_request',
  description: 'Fetches the content of a GitHub pull request',
  parameters: z.object({
    owner: z.string(),
    repo: z.string(),
    prNumber: z.number(),
  }),
  execute: async ({ owner, repo, prNumber }) => {
    // Call GitHub API
    const response = await fetch(
      `https://api.github.com/repos/${owner}/${repo}/pulls/${prNumber}/files`
    );
    return await response.json();
  },
};
```

**Step 3: Create Your Agent**

```typescript
// app/api/review/route.ts
import { openai } from '@ai-sdk/openai';
import { generateText } from 'ai';
import { fetchPRTool } from '@/tools/fetch-pr';

export async function POST(req: Request) {
  const { prUrl } = await req.json();

  const result = await generateText({
    model: openai('gpt-4-turbo'),
    tools: {
      fetchPR: fetchPRTool,
    },
    system: `You are a code reviewer. Analyze pull requests and provide:
    1. What the code does
    2. Potential issues or bugs
    3. Suggestions for improvement
    4. Positive feedback on good practices

    Be constructive and specific.`,
    prompt: `Review this pull request: ${prUrl}`,
  });

  return Response.json({ review: result.text });
}
```

**Step 4: Build the Frontend**

```typescript
// app/page.tsx
'use client';

import { useState } from 'react';

export default function Home() {
  const [prUrl, setPrUrl] = useState('');
  const [review, setReview] = useState('');
  const [loading, setLoading] = useState(false);

  const handleReview = async () => {
    setLoading(true);
    const response = await fetch('/api/review', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ prUrl }),
    });
    const data = await response.json();
    setReview(data.review);
    setLoading(false);
  };

  return (
    <main className="p-8">
      <h1 className="text-2xl font-bold mb-4">AI Code Reviewer</h1>
      <input
        type="text"
        value={prUrl}
        onChange={(e) => setPrUrl(e.target.value)}
        placeholder="Enter GitHub PR URL"
        className="border p-2 w-full mb-4"
      />
      <button
        onClick={handleReview}
        disabled={loading}
        className="bg-blue-500 text-white px-4 py-2 rounded"
      >
        {loading ? 'Reviewing...' : 'Review PR'}
      </button>
      {review && (
        <div className="mt-4 p-4 bg-gray-100 rounded">
          <pre className="whitespace-pre-wrap">{review}</pre>
        </div>
      )}
    </main>
  );
}
```

That's it. You just built an AI agent.

### Part 6: Common Patterns You'll Use

**Pattern 1: RAG (Retrieval Augmented Generation)**

Your agent needs knowledge it wasn't trained on. RAG lets you give it context.

```typescript
// 1. Store knowledge in a vector DB
await vectorStore.upsert({
  id: 'doc-1',
  content: 'Your documentation...',
  embedding: await generateEmbedding('Your documentation...'),
});

// 2. Retrieve relevant knowledge
const relevant = await vectorStore.query({
  query: userQuestion,
  topK: 3,
});

// 3. Inject into prompt
const result = await generateText({
  model: openai('gpt-4'),
  prompt: `Context: ${relevant.join('\n\n')}\n\nQuestion: ${userQuestion}`,
});
```

Use this for: chatbots with custom knowledge, documentation assistants, domain-specific agents.

**Pattern 2: Multi-Agent Systems**

Sometimes you need multiple specialized agents working together.

```typescript
const researcher = createAgent({
  name: 'researcher',
  tools: [searchWeb, readArticle],
  prompt: 'Find and summarize information',
});

const writer = createAgent({
  name: 'writer',
  tools: [],
  prompt: 'Write clear, engaging content',
});

const orchestrator = async (topic: string) => {
  const research = await researcher.run(topic);
  const content = await writer.run(research);
  return content;
};
```

Use this for: complex workflows, specialized tasks, separation of concerns.

**Pattern 3: Streaming Responses**

Users hate waiting. Stream responses as they're generated.

```typescript
import { streamText } from 'ai';

export async function POST(req: Request) {
  const { prompt } = await req.json();

  const result = await streamText({
    model: openai('gpt-4'),
    prompt,
  });

  return result.toAIStreamResponse();
}
```

```typescript
// Frontend
const { messages, input, handleSubmit } = useChat({
  api: '/api/chat',
});
```

Use this for: chat interfaces, long-form generation, better UX.

### Part 7: The Gotchas

**Gotcha 1: Cost**

LLM calls cost money. A complex agent can burn through $100 in a day.

Solutions:
- Cache aggressively
- Use cheaper models for simple tasks (GPT-3.5 for routing, GPT-4 for hard stuff)
- Set rate limits
- Monitor usage religiously

**Gotcha 2: Latency**

LLM calls are slow. 2-10 seconds per request.

Solutions:
- Stream responses (users perceive it as faster)
- Use parallel calls when possible
- Cache common queries
- Set user expectations (progress indicators)

**Gotcha 3: Reliability**

LLMs fail. They hallucinate. They refuse requests. They time out.

Solutions:
- Retry logic (3 attempts with exponential backoff)
- Fallback models (if GPT-4 fails, try Claude)
- Validation (check outputs before using them)
- Error boundaries (graceful degradation)

**Gotcha 4: Security**

Users will try to jailbreak your agent. They'll inject prompts. They'll try to extract your system prompts.

Solutions:
- Input validation
- Output filtering
- Separate user input from system prompts
- Rate limiting
- Monitoring for abuse

### Part 8: Learning Path

**Month 1: Foundations**
- Build a chatbot with streaming
- Add RAG to a simple use case
- Implement basic tool calling
- Set up observability

**Month 2: Patterns**
- Build a multi-agent system
- Implement conversation memory
- Add error handling and retries
- Optimize costs

**Month 3: Production**
- Deploy to production
- Add monitoring and alerts
- Implement security measures
- A/B test different prompts

**Month 4+: Advanced**
- Fine-tune models for your use case
- Build custom tools and integrations
- Explore autonomous agents
- Contribute to open source

### Part 9: Resources

**Courses:**
- DeepLearning.AI - "Building Systems with the ChatGPT API" (free)
- "Full Stack LLM Bootcamp" by The Full Stack (free on YouTube)

**Documentation:**
- Vercel AI SDK docs (excellent examples)
- OpenAI Cookbook (practical patterns)
- Anthropic's prompt engineering guide

**Communities:**
- LangChain Discord
- AI Engineer community
- r/LocalLLaMA for open-source models

**People to Follow:**
- Swyx (@swyx) - AI Engineer founder
- Simon Willison (@simonw) - Practical AI projects
- Riley Goodside (@goodside) - Prompt engineering wizard
- Andrej Karpathy (@karpathy) - AI fundamentals

### Part 10: The Real Talk

Is AI going to replace frontend developers? No.

Is AI going to change what frontend developers do? Absolutely.

In 2026, the best frontend developers are the ones who can:
1. Build traditional UIs (still necessary)
2. Integrate AI capabilities (increasingly expected)
3. Design around AI limitations (new skill)
4. Optimize for cost and latency (critical)

You don't need to become an ML researcher. You need to learn how to build products with a new primitive.

And that's what you already do. Every time a new framework drops. Every time a new browser API launches. Every time the platform evolves.

This is just the next evolution.

### Getting Started Today

Here's what to do right now:

1. **Build something small.** A chatbot. A summarizer. Anything that calls an LLM API.
2. **Ship it.** Put it on the internet. Even if it's imperfect.
3. **Share what you learned.** Write a post. Make a video. Tweet about it.
4. **Repeat.** Every week, build something slightly more complex.

In six months, you'll be dangerous.

In a year, you'll be ahead of 90% of developers.

The opportunity is now. The barrier to entry is lower than ever. And your existing skills are more valuable than you think.

What are you going to build?

---

**I'm documenting my journey from React to AI at [chantastic.org](https://chantastic.org). Follow along on [Twitter/X @chantastic](https://twitter.com/chantastic).**

---

## 5. Short-Form Video Script: "React Patterns vs AI Agent Patterns" (60 seconds)

**Platform: TikTok / YouTube Shorts / Instagram Reels**

### VISUAL DIRECTIONS & SCRIPT

**[0:00-0:03]**
**VISUAL: Quick zoom into Michael's face, energetic**
**TEXT OVERLAY: "React dev learns AI"**

MICHAEL: "I've been writing React for 10 years. Just started building AI agents. They're the same thing."

---

**[0:03-0:10]**
**VISUAL: Split screen - React code left, AI agent code right**
**TEXT OVERLAY: "COMPOSITION"**

MICHAEL: "React: Small components that combine."

**VISUAL: Highlight component composition**

MICHAEL: "AI Agents: Small tools that compose."

**VISUAL: Highlight tool composition**

---

**[0:10-0:17]**
**VISUAL: Animation showing data flow downward, events upward**
**TEXT OVERLAY: "PROPS DOWN, EVENTS UP"**

MICHAEL: "React: Props down, events up."

**VISUAL: Switch to agent diagram**

MICHAEL: "AI Agents: Data down, results up."

**VISUAL: Same flow pattern highlighted**

---

**[0:17-0:24]**
**VISUAL: Code with error boundary**
**TEXT OVERLAY: "ERROR BOUNDARIES"**

MICHAEL: "React: Error boundaries contain failures."

**VISUAL: Switch to agent error handling**

MICHAEL: "AI Agents: Error boundaries contain LLM failures."

**VISUAL: Show graceful fallback**

---

**[0:24-0:31]**
**VISUAL: Context provider code**
**TEXT OVERLAY: "CONTEXT (USE SPARINGLY)"**

MICHAEL: "React: Context for global stuff only."

**VISUAL: Switch to agent context**

MICHAEL: "AI Agents: Token budget for critical info only."

**VISUAL: Show bloated vs. minimal context**

---

**[0:31-0:40]**
**VISUAL: Fast cuts showing multiple examples**
**TEXT OVERLAY: "SAME PATTERNS"**

MICHAEL: "Single responsibility. Unidirectional flow. Separation of concerns. Declarative over imperative."

**VISUAL: Quick visual for each pattern**

---

**[0:40-0:50]**
**VISUAL: Back to Michael, direct to camera**
**TEXT OVERLAY: "The syntax changes. The patterns don't."**

MICHAEL: "The syntax changes. The APIs change. The primitives change. But the patterns? They're the same. React didn't teach me React. It taught me to see patterns."

---

**[0:50-0:60]**
**VISUAL: End card with call to action**
**TEXT OVERLAY: "@chantastic - Follow for more"**

MICHAEL: "And now I see them everywhere. What patterns have you noticed?"

**VISUAL: Like/Follow/Comment reminders**

---

### PRODUCTION NOTES:

**Pacing:** Fast cuts, high energy, punchy
**Music:** Upbeat, tech-y, not too aggressive
**Captions:** Always on, large text, high contrast
**Aspect Ratio:** 9:16 (vertical)
**Hook:** First 3 seconds are critical - make it bold
**Visuals:** Code should be readable even on mobile
**Color grading:** Bright, poppy, engaging
**B-roll:** Use simple animations for code concepts
**End screen:** Clear CTA (follow for more)

---

## 6. Newsletter Issue: "Why I'm Pivoting from React to AI (And Why You Should Too)"

**Subject Line:** "After 10 years of React, I'm pivoting to AI (here's why)"

---

Hey friend,

I need to tell you something I've been thinking about for months.

After a decade of building React apps, I'm pivoting to AI.

Not abandoning React. Not saying it's dead. But fundamentally shifting where I spend my time and energy.

Here's why—and why you might want to consider the same.

### The Pattern I Kept Seeing

Over the last year, I kept having the same conversation:

**Client:** "Can you build us a React app?"
**Me:** "Sure, what does it do?"
**Client:** "It's like [existing app] but with AI features."

At first, the AI part was small. A chatbot. A recommendation. A summary.

Now? The AI IS the app. The React part is just the wrapper.

And I realized: I'm on the wrong side of the value creation.

### What Changed

I used to think AI was for researchers and ML engineers. People with PhDs who understand transformers and attention mechanisms.

Turns out, that's like thinking you need to understand V8 internals to build a web app.

You don't.

What you need is the same thing you've always needed: **the ability to build products people want to use.**

And guess what? As a frontend developer, you're already excellent at that.

### The Skills That Transfer

Here's what surprised me most: **React made me better at building AI agents.**

Pattern recognition. Component composition. State management. Error handling. User experience.

All of it applies.

The LLM is just another component in your system. A weird, probabilistic, sometimes-hallucinates component. But still just a component.

You know how to build around unreliable APIs. You know how to handle errors gracefully. You know how to manage state across async operations.

That's 80% of building AI agents.

### What I'm Building

I spent the last three months going deep on AI agents. Not chatbots. Actual agents that take actions, use tools, and complete tasks.

I built:
- A content research assistant that finds and summarizes articles
- A code reviewer that analyzes PRs and suggests improvements
- A personal CRM that tracks conversations and suggests follow-ups

None of them are perfect. All of them are useful. And I learned more building them than I did reading 100 articles.

### The Opportunity

Here's what I see happening:

**2023:** "We need a chatbot."
**2024:** "We need AI features."
**2025:** "We need AI-native products."
**2026:** "AI is just expected."

By 2027, saying "our app has AI" will be like saying "our app has a database."

Of course it does. That's not a differentiator. That's table stakes.

The opportunity is NOW. While companies are still figuring this out. While developers are still learning. While the best practices are still being written.

In two years, this will be commoditized. Right now, it's wide open.

### What You Should Do

I'm not saying quit your job and go all-in on AI. I'm saying start building.

**This week:**
Pick a small problem. Build a tiny AI tool that solves it. Ship it.

**This month:**
Build something slightly more complex. Add tools. Add memory. Add error handling.

**This quarter:**
Build something you can charge money for. Even if it's just $10/month.

**This year:**
Be the person on your team who knows how to build with AI.

You don't need to be an expert. You just need to be ahead of the curve.

### Resources to Get Started

If you're ready to dive in, here's where I'd start:

**Quickstart (this weekend):**
1. Get an OpenAI API key
2. Follow the Vercel AI SDK tutorial
3. Build a chatbot
4. Add one custom tool
5. Deploy it

**Go Deeper (this month):**
1. Learn about RAG (Retrieval Augmented Generation)
2. Build a multi-agent system
3. Add observability (LangSmith or similar)
4. Optimize for cost and latency

**Level Up (this quarter):**
1. Build something people will pay for
2. Share your learnings publicly
3. Contribute to open source AI tools
4. Join AI developer communities

### What I'm Doing Next

I'm documenting everything I learn. Every mistake. Every breakthrough. Every pattern.

I'm building in public. Sharing code. Writing guides. Making videos.

Not because I'm an expert. Because I'm learning. And I believe we learn faster together.

If you want to follow along:
- **Blog:** [chantastic.org/ai](https://chantastic.org/ai) (weekly posts)
- **Twitter:** [@chantastic](https://twitter.com/chantastic) (daily learnings)
- **GitHub:** [github.com/chantastic](https://github.com/chantastic) (all my code)
- **YouTube:** [youtube.com/@chantastic](https://youtube.com/chantastic) (build videos)

### The Real Talk

Am I scared I'm making the wrong bet? Absolutely.

Am I worried I'm too late? Sometimes.

Am I concerned I don't know enough? Every day.

But here's what I know for sure: **Waiting for certainty is a guarantee you'll be too late.**

The best time to start was six months ago. The second best time is today.

I'm starting today. Join me?

Let me know if you're in. Just hit reply. I read every email.

— Michael

P.S. If you know someone who's thinking about learning AI development, forward this to them. They'll thank you later.

P.P.S. What's your biggest question about getting started with AI? Reply and let me know. I'll answer it in next week's newsletter.

---

## 7. Conference Talk Pitch: "Hot Garbage 2: AI Edition"

### Talk Title
**"Hot Garbage 2: AI Edition - Why Your AI Code Is a Mess (And Why That's Okay)"**

### Format
30-minute talk (25 minutes + 5 minutes Q&A)

### Abstract (250 words)

Remember when your React code was a mess? When you had 2000-line components, prop drilling nightmares, and useState soup?

Welcome to AI development in 2026. It's 2014 all over again.

In this talk, I'll show you the "hot garbage" AI code we're all writing—the massive prompts, the tool-calling spaghetti, the agents that argue with themselves—and explain why that's not just okay, it's necessary.

Just like we had to write bad React code before we discovered hooks, composition, and server components, we're writing bad AI code today to discover the patterns of tomorrow.

I'll share:

- **The Hall of Shame:** Real examples of terrible AI code (including mine)
- **Why It's Terrible:** The specific anti-patterns that make AI code unmaintainable
- **Why That's Okay:** How messes lead to breakthroughs (see: React, 2013-2016)
- **The Emerging Patterns:** What's starting to work (composition, orchestration, boundaries)
- **The Future:** What AI code might look like when we figure this out

This isn't a best practices talk. There are no best practices yet. This is a "we're all learning together" talk for developers building with AI right now, in the messy middle, before the patterns solidify.

If you wrote messy React code in 2014 and learned from it, you'll love this talk.

If you're writing messy AI code in 2026, you'll feel seen.

### Talk Outline (30 minutes)

**INTRO (2 minutes)**
- Who I am: 10 years React, 6 months AI
- Thesis: We're in the "messy middle" of AI development
- Like React in 2014, we're figuring it out as we go

**PART 1: THE HALL OF SHAME (8 minutes)**

*Real examples of terrible AI code (anonymized but real)*

**Example 1: The Prompt Monolith**
- Show a 2000-token prompt that tries to explain everything
- Why it fails: LLMs get confused, hallucinate, ignore parts
- The React equivalent: 2000-line components

**Example 2: The Tool Tornado**
- Agent with 30+ tools, picks wrong ones constantly
- Why it fails: Decision paralysis, wrong abstractions
- The React equivalent: Props drilling through 10 components

**Example 3: The Loop of Doom**
- Agent gets stuck calling the same tool repeatedly
- Why it fails: No state management, no exit conditions
- The React equivalent: Infinite useEffect loops

**Example 4: The Error Abyss**
- Agent crashes on first API failure, no recovery
- Why it fails: No error boundaries, no resilience
- The React equivalent: One broken component crashes whole app

**Example 5: The Context Explosion**
- Injecting 50k tokens of "helpful context"
- Why it fails: Signal lost in noise, high cost, slow
- The React equivalent: Everything in global state

**PART 2: WHY IT'S TERRIBLE (5 minutes)**

*The specific anti-patterns*

- **No Separation of Concerns:** Everything in one prompt
- **Tight Coupling:** Tools that know about other tools
- **No Error Boundaries:** Failures cascade
- **State Management Chaos:** No clear data flow
- **Testing? What Testing?:** Can't test, don't test
- **No Observability:** Black boxes all the way down

Sound familiar? This is React in 2013.

**PART 3: WHY THAT'S OKAY (5 minutes)**

*Why mess leads to breakthrough*

**React's Journey:**
- 2013: Mixins (terrible)
- 2015: Class components (better, still messy)
- 2016: Higher-order components (complicated)
- 2018: Render props (closer)
- 2019: Hooks (breakthrough!)
- 2024: Server components (next evolution)

We had to try everything else first. The mess taught us what NOT to do.

**AI's Current State:**
- 2023: One massive prompt (mixins era)
- 2024: Multiple agents arguing (HOC era)
- 2025: Orchestration patterns emerging (render props era)
- 2026: ??? (we're here)
- 2027+: The patterns solidify

We're in the exploration phase. This is EXACTLY when you should be making messes.

**PART 4: THE EMERGING PATTERNS (7 minutes)**

*What's starting to work*

**Pattern 1: Composition Over Complexity**
- Small, focused agents/tools
- Clear responsibilities
- Combine at orchestration layer
- Code example: Show the difference

**Pattern 2: Unidirectional Data Flow**
- Input → Agent → Tool → Result → Output
- No circular dependencies
- Clear state ownership
- Diagram: Show the flow

**Pattern 3: Error Boundaries**
- Try/catch at every level
- Fallback behaviors
- Graceful degradation
- Code example: Resilient agent

**Pattern 4: Observability First**
- Log everything
- Trace decisions
- Measure performance
- Tool demo: LangSmith view

**Pattern 5: Constraints Enable Creativity**
- Fewer tools = better decisions
- Shorter prompts = clearer thinking
- Focused agents = predictable behavior
- Real example: Before/after

**PART 5: WHAT COMES NEXT (3 minutes)**

*The future of AI code*

**What I Think Will Happen:**
- Patterns will emerge (already starting)
- Frameworks will codify them (already happening)
- Best practices will solidify (2-3 years)
- New mess will emerge (always)

**What You Should Do:**
- Build messy things NOW
- Share what you learn
- Don't wait for best practices
- Document the failures

**The Real Lesson:**
The mess is where innovation happens. Clean code comes later.

**CONCLUSION (2 minutes)**

- We're in the most exciting time: pre-patterns
- Your mess today = someone's pattern tomorrow
- React taught us to embrace the mess
- AI is teaching us the same lesson again

**Final thought:**
Don't be afraid of hot garbage. Some of the best ideas started as trash.

Build messy. Learn fast. Share everything.

See you in the mess.

**Q&A (5 minutes)**

---

### Why This Talk?

**1. Timely:** Everyone's building AI, few people are talking about how messy it is
**2. Relatable:** Developers remember their messy React code—this makes AI approachable
**3. Honest:** No hype, no "I'm an expert," just shared struggle
**4. Actionable:** Real patterns emerging from real mess
**5. Entertaining:** "Hot Garbage" worked before, this is a natural sequel

### Target Audience

- Frontend/fullstack developers exploring AI
- Teams adding AI features to existing products
- Technical leaders evaluating AI strategies
- Anyone who remembers the early React days

### Deliverables

- 25-minute talk with live code examples
- Slides (will be designed, not text-heavy)
- GitHub repo with all example code
- Follow-up blog post with extended content

### Previous Speaking Experience

- "Hot Garbage: Clean Code is Dead" (multiple conferences)
- React Rally (multiple years)
- Various React and frontend conferences
- 10+ years of teaching/speaking experience

### What Makes This Different

Most AI talks are either:
1. Too academic (transformers, attention mechanisms)
2. Too surface-level (ChatGPT wrappers)
3. Too hype-y ("AI will change everything!")

This talk is:
- Practical (real code, real problems)
- Honest (showing failures, not just successes)
- Pattern-focused (teaching mental models)
- Community-oriented (we're learning together)

### Talk Goals

Attendees will leave with:
1. Permission to write messy AI code
2. Awareness of common anti-patterns
3. Emerging patterns they can use today
4. Confidence that their existing skills apply
5. Excitement to build and share

### Additional Notes

- All code examples will be available on GitHub
- Live demos (with recorded backups)
- Interactive elements (show of hands, quick polls)
- Memes and humor (this is "Hot Garbage" after all)
- Inclusive and accessible (code large, concepts clear)

---

**Contact:**
Michael Chan (@chantastic)
[Email / Website / Social]

---

# END OF DOCUMENT

---

## Usage Notes

All 7 content pieces are complete and ready to use. Here's how to deploy them:

### Immediate Actions:
1. **Blog Posts (1 & 4):** Edit for voice, add images, publish
2. **Twitter Thread (2):** Copy-paste, schedule with slight timing between tweets
3. **Newsletter (6):** Personalize intro, add any current updates, send
4. **Conference Talk (7):** Submit to conferences, iterate on abstract based on feedback

### Production Required:
5. **YouTube Video (3):** Script is ready, needs filming and editing
6. **Short-Form Video (5):** Script is ready, needs filming and fast-paced editing

### Adaptation Tips:
- All pieces maintain Michael's voice: honest, practical, pattern-focused
- Code examples are illustrative—swap in actual working code
- Adjust length based on platform/audience
- Add personal anecdotes where marked
- Update links and CTAs to match current projects

### Distribution Strategy:
1. Start with quick wins: Twitter thread + Newsletter
2. Follow with blog posts (longer shelf life)
3. Produce videos (highest production effort, highest engagement)
4. Submit conference talk (longest lead time, biggest reach)

All content reinforces the same themes: patterns transfer, mess is okay, community learning, practical over hype.

