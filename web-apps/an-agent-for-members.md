---
description: "Give a web app's members an agent that works in the app's own terms: your foundation's tools, run in the page as the member, on the site owner's own model key."
---

# An Agent for Your Members

A web app can give its members an agent that works in the app's own terms: it drafts a course from
an instructor's notes, or fills in a request from what a client describes. The agent talks with the
member in your foundation's pages, and does its work through tools your foundation provides, run in
the page as the member. The model's work runs on the site's
[Application Engine](./the-application-engine.md), on the site owner's own Anthropic API key.

> **Audience:** foundation developers building a solution, and the agents working for them. The
> parts of a solution are in [Building a Solution](./building-a-solution.md). The SDK's reference
> for the agent is the **[`@uniweb/sdk`](https://www.npmjs.com/package/@uniweb/sdk)** README, under
> *The site's agent*.

---

## Who decides what

| | decides |
|---|---|
| **The site's owner**, in the Solution Owner Console | whether there is an agent, on their own key; which members may use it, by team or by role; which of your tools it offers; instructions of their own; the model; how much it may spend each month, for the site and for each member, and a member's amount by team, such as more for those who bought a higher plan |
| **Your foundation** | the tools it can offer and what each does, the instructions for your app's work, and the pages where members meet the agent |
| **The member** | what they ask, and the files they give it |

The agent is the owner's: they pay their model provider directly, and nobody may use it until they
admit someone. The engine sends the owner's instructions first, then your foundation's.

---

## Declaring tools

A tool is something your foundation's code does when the agent asks for it: show a drafted course,
look up an entry, add a quiz to a module. Declare each in a file of its own in `src/tools/`, named
for the tool:

```js
// src/tools/draft_course.js
export default {
  label: 'Draft a course',
  description:
    'Draft a whole course from what the instructor gave: its modules, lessons and quizzes. ' +
    'The instructor reviews the draft before anything is saved.',
  input_schema: {
    type: 'object',
    properties: {
      title: { type: 'string' },
      modules: { type: 'array', items: { type: 'object' } },
    },
    required: ['title', 'modules'],
  },
}
```

- The file's name is the tool's: 1 to 128 letters, digits, `_` or `-`. A file whose name starts with
  `_` is left out, and `.js`, `.json`, `.yml` and `.yaml` files all count.
- `description` is what the agent reads to know when to use the tool, and what the owner reads to
  choose it. `label`, which is optional, is the owner's short name for it.
- `input_schema` is a JSON Schema of what the agent writes for the tool. A tool with none takes no
  input.
- The build refuses a tool it can't offer, and says why.

Once the site is published with a foundation version that declares them, the owner sees your tools
by their labels and descriptions and chooses which the agent may use. The engine refuses a tool the
owner didn't choose, and the SDK sends only those the owner offers, so the agent never sees the
others.

---

## A page with the agent

`useAgent` from [`@uniweb/sdk`](https://www.npmjs.com/package/@uniweb/sdk) reads whether the viewer
may use the agent, and keeps their conversation with it. Your code imports the same declaration the
build read, and gives the tool its `run`:

```jsx
import { useState } from 'react'
import { useAgent } from '@uniweb/sdk'
import draftCourse from '../../tools/draft_course.js'

export default function CourseDrafting() {
  const [draft, setDraft] = useState(null)
  const agent = useAgent({
    name: 'drafting',
    instructions: 'You help an instructor turn their notes into a course. Draft it with draft_course, then ask what to change.',
    richText: true,
    tools: {
      draft_course: {
        ...draftCourse,
        run: (course) => {
          setDraft(course)
          return 'The draft is shown to the instructor, who saves it when it is right.'
        },
      },
    },
  })
  if (agent.status !== 'ready') return null
  return (
    <>
      <Chat turns={agent.turns} working={agent.working} onSend={agent.send} onStop={agent.stop} />
      {draft && <CoursePreview course={draft} />}
    </>
  )
}
```

**Show the agent only where it is `ready`.** `status` is `ready` for a member the owner admitted,
`forbidden` for one they didn't, `none` while the owner has it off, and `absent` with no one signed
in or no engine. As with every feature of the engine, when the answer is no, draw nothing, unless
there is something the member can buy.

**Offer what lets them in, or what gives them more.** Where the owner sells use of the agent, its
teams filled by what members buy (a [team the engine keeps by condition](../reference/blueprint.md#a-team-the-engine-keeps-by-condition)),
`agent.offerings` names the store's offerings the member could buy: for `forbidden`, those that would
let them in, and for `ready`, those that would raise their month. It lists only what they may buy
and don't hold yet, by the ids `useStore()` lists, and is absent when there is nothing. So the page
shows the store's own offering and its Buy, and names nothing of the owner's store:

```jsx
const agent = useAgent({ agent: 'tutor', tools })
const { offerings, stateOf, buy } = useStore()
const unlock = offerings.filter((o) => agent.agent?.offerings?.includes(o.id))

if (agent.status === 'forbidden') return unlock.map((o) => <BuyButton key={o.id} offering={o} state={stateOf(o)} onClick={() => buy(o)} />)
```

After a purchase, read the agent again with `refresh()`.

**Draw the conversation from `turns`.** Each turn has a `kind`: the member's words and files, the
agent's words as they stream, each tool it asks for with its `status`, and a note where it stopped
other than by answering, such as at the length a reply may have. `send(text, { files })` sends the
member's words, `stop()` stops the reply or the tool running, and `reset()` starts over. A tool turn
that is `held` waits for the member to confirm what it holds: draw what it would do, and call
`confirm(turn.id)` or `cancel(turn.id)` with the member's answer. Leave the member's input open
while it waits: a message they send then is their answer, as a person says "no, make it…", the work
cancelled and their words sent after the tool's answer. The README lists every turn and state, and
the SDK's [ready-made panel](#a-ready-made-panel) draws them all.

**A reply that ends early is kept as far as it came.** Whether the member stopped it, the
connection dropped, or it reached the length a reply may have, what the page shows is what the agent
will be sent, and the member goes on from it, such as by asking the agent to carry on. Its note says
why it ended: `stopped`, `interrupted` or `cut-off`. A message that brought nothing back, because
the model's provider was busy or the engine couldn't be reached, is sent again by itself, twice at
most, before `actionError` says why. `canRetry` is then true, and `retry()` sends it again when the
member asks: offer it only then, since a failure a moment doesn't change, such as the month's
credits spent, comes back the same.

**Draw the agent's words as rich text.** What the agent writes can come from what a member gave it,
a PDF included, so never draw its Markdown as HTML. Ask for `useAgent({ …, richText: true })`, and
each of the agent's turns also holds its words as your site's rich text, `turn.richText`, which kit's
`<Prose>` draws as it draws every rich text, any HTML in it staying the text it is. The reader that
makes it loads as the first message is sent, so until it has, the first time, `richText` is `null`:
show `turn.text` as it is.

**A conversation lasts the visit.** It is kept under its `name`, so a member who leaves the page and
comes back finds it, until they sign out. Two pages that use the same name share one conversation.

---

## Writing a tool's `run`

The tool runs in the page, as the member, so **the agent can do nothing the member couldn't do on a
screen**: the engine checks every write against the member's own access, whatever the agent asked.
The owner decides who may talk to the agent; the member's access decides what its tools may change.

- **Answer the agent in words.** What `run` returns is what the agent is told: text, or any other
  value, sent as JSON. Keep it short, since it goes again with every message after. An answer is
  sent whole up to 100,000 characters, and cut there, the agent told how long it was, so a tool that
  reads a lot answers with a part of it, as `find` answers with a page.
- **Refuse by throwing.** The agent is told why, the error's message or the engine's refusal, and
  can try another way. To refuse for problems the agent can correct, throw an error that holds them
  as `problems`, one line each naming where it is (`modules[2].title: is required`): the tool's turn
  shows them as `problems`, as it does for an input that doesn't fit its `input_schema`, so your
  page lists them without reading the answer's words.
- **Describe the input fully in `input_schema`.** The SDK checks what the agent writes against it
  before your `run`: an input that doesn't fit is answered with its problems, and the agent sends it
  again. Check what a schema can't say, such as whether a date comes after another, as you would a
  form's. An `input_schema` may be a function, asked once when the conversation starts, for a schema
  made from what the page reads, such as a type's definition.
- **Name entries by their handles.** `run(input, { handles })`: `handles.of(uuid)` gives an entry's
  short name for the conversation, the last 8 hex digits of its uuid, and `handles.uuid(text)` finds
  the entry the agent named by one, so the agent never copies a whole uuid.
- **Take a file the member attached by its name.** `run(input, { files })`: each file the member
  attached in the conversation, by the name the agent was told, `{ name, kind, file }`. A file keeps
  its own name, or where an earlier one has it, takes a number (`photo (2).jpg`).
- **Leave a change for the member to confirm.** `run(input, { confirm })`: `await confirm(held)`
  holds the tool's work, its turn showing `held`, what you gave, until the member confirms or
  cancels it in your page, and answers whether they confirmed. A member who stops the agent, or
  writes instead, has confirmed nothing. A tool can also prepare a change and leave saving it to the member's own click,
  as `draft_course` does above.
- **Name the conversation by what it made.** `run(input, { title })`: `title(text)` gives the saved
  conversation that title, in place of the member's first words, which two conversations begun the
  same way share. Call it when what the tool made is what the conversation is about.
- **Let a long tool stop.** `run(input, { signal })` is given a signal that aborts when the member
  stops. Once they do, the conversation goes on without waiting for the tool's answer.

---

## Tools for your entries

Much of what a member asks the agent is about their entries: find last week's order, add a lesson,
move a step up. `entryTools` from `@uniweb/sdk/tools` makes the tools for that, for a type your
foundation names, each doing a whole job in one call, as the member:

```jsx
import { useAgent } from '@uniweb/sdk'
import { entryTools } from '@uniweb/sdk/tools'
import findTasks from '../../tools/find_tasks.js'
import readTask from '../../tools/read_task.js'
import addTask from '../../tools/add_task.js'
import changeTask from '../../tools/change_task.js'
import removeTask from '../../tools/remove_task.js'

const tasks = entryTools('@/task')
const agent = useAgent({
  name: 'tasks',
  instructions: 'You help a member plan their tasks.',
  tools: {
    find_tasks: tasks.find(findTasks),
    read_task: tasks.read(readTask),
    add_task: tasks.add(addTask),
    change_task: tasks.change(changeTask),
    remove_task: tasks.remove(removeTask, { confirm: true }),
  },
})
```

Each tool's file in `src/tools/` gives its label and description, which the owner chooses by and the
agent reads; the SDK gives it its input and what it does:

| tool | does |
|---|---|
| find | lists the entries the member may read, newest first, each by its handle and its brief, or those with a field of their brief that holds the words the agent gives, as it gives them, case aside |
| read | shows one entry |
| add | makes an entry from the agent's draft of it |
| change | sets fields, and adds, removes and moves items, all at once or none of it |
| remove | removes an entry |

The agent reads an entry as short YAML, each list item with its id, and drafts a new one the same
way:

```yaml
# 1b2a40c3, an entry of @acme/task
brief:
  title: Bake
steps:
  - # item 10
    title: Plan
    current: true
    note:
      text: Sketch first
  - # item 11
    title: Build
```

A change names what it changes by those ids, as in `{ op: 'set', item: 10, fields: { title: 'Plan
it' } }`, `{ op: 'add', section: 'steps', after: 10, fields: { title: 'Prove' } }`, `{ op: 'remove',
item: 11 }` or `{ op: 'move', item: 11, after: 'first' }`. A rich text is written in Markdown, a
translated field in the page's language, and a file field takes a file's address, or the name of a
file the member attached: a member who sends a photo and asks for it on a listing gets it there. A
tool answers in a few lines: what it did, or each problem where it is, with nothing written, so the
agent corrects it and tries again.

A write is guarded as the member's own writes are: one made over someone else's change is refused,
and the agent is told to read the entry again. The engine checks every write against the member's
access. With `confirm: true`, for all of a type's tools or for one, each write waits for the member
to confirm it. A file the member attached is uploaded once they have confirmed, just before the
write, so a cancelled write uploads nothing. A secret is never shown to the agent or written by it:
the member sets one in your page.

### A tool of your own

The same pieces are there for a tool you write, such as one that saves a draft only once the member
has looked at it:

- `entryText(entity, definition, { handles })` is an entry as the agent reads it.
- `draftSchema(definition)` is the JSON Schema of a draft of an entry of a type, for a tool's
  `input_schema`, each field described in the type's own words.
- `itemsOfDraft(definition, draft, { handles, files })` checks a draft against its type and makes it
  into the items `createEntity` takes. Its `problems` name where each is, in words the agent corrects
  the draft by. With `files`, a file field may name a file the member attached.
- `uploadAttached(items, { entity })` uploads each file the member attached that the items hold, and
  puts the address it is served from in its place.
- `richTextOf(markdown)` and `markdownOf(doc)` turn Markdown and stored rich text into each other.

```jsx
import { createEntity, readDefinition, uuidv7 } from '@uniweb/sdk/client'
import { draftSchema, itemsOfDraft, uploadAttached } from '@uniweb/sdk/tools'
import draftCourse from '../../tools/draft_course.js'

const draft_course = {
  ...draftCourse,
  input_schema: async () => draftSchema(await readDefinition({ schema: '@/course' })),
  run: async (draft, { handles, files, confirm }) => {
    const definition = await readDefinition({ schema: '@/course' })
    const { items, problems } = await itemsOfDraft(definition, draft, { handles, files })
    if (problems.length) throw Object.assign(new Error('Not saved.'), { problems })
    if (!(await confirm({ items }))) return 'The instructor kept it unsaved.'
    const uuid = uuidv7()
    await createEntity({ schema: '@/course', uuid, items: await uploadAttached(items) })
    return `Saved the course ${handles.of(uuid)}.`
  },
}
```


### Pictures the agent draws

`pictureTool` from `@uniweb/sdk/tools` is a whole tool, `run` included: the agent describes a
picture, the site's backend draws it on the owner's key for pictures, and the tool uploads it as the
member and answers the agent its address, which the agent can put in an image field or in Markdown.
Offer it with a file of its own, whose name is the tool's:

```js
// src/tools/draw_picture.js
export { pictureTool as default } from '@uniweb/sdk/tools'
```

and give it to the conversation as it is:

```js
import drawPicture from '../../tools/draw_picture.js'
useAgent('drafting', { tools: { draft_course, draw_picture: drawPicture } })
```

It carries `uses: 'pictures'`, so registering the foundation tells the site's backend that its agent
draws, and the owner is asked for a key for pictures beside the model's. The foundation names what
its agent does, never a key or a vendor. A conversation sends the tool only to a member whose agent
may draw, where the owner holds that key and offers the tool. A drawing counts against the member's
month, as a message does. For words of your own, spread it: `export default { ...pictureTool,
label: 'Draw a picture' }`.

---

## Files, and what a conversation costs

A member can give the agent pictures, PDFs and texts, such as Markdown, CSV or JSON:
`send(text, { files })` reads each by its bytes, whatever its name, and refuses any other file
before anything is sent. A picture larger than 1024 pixels on its longest side goes as a smaller
copy, and one that size or smaller as it is, without its location and camera data. The agent is told
each file's name, so it can give a tool the file.

Each message sends the whole conversation again, files included, so a file costs again with every
message after it. Send a file once, and keep what the agent made of it rather than the file. The
model's provider keeps what each message sent for an hour, so a message within the hour is charged a
small part of what came before it, and one after it the whole: a long conversation costs most when
its member comes back to it later, so offer a new conversation for a new task. A conversation that
grows larger than the engine takes is refused `too-large`, and the message is left out, so the
member can send it with less, or start over.

The owner limits each month's spending, for the site and for each member, in credits, and may give
a team's members an amount of their own, more for a higher plan or less for a free one. A member's
month is the highest amount among their teams that have one, and the member's limit otherwise. `credits` from
`useAgent` is the member's month, `{ period, used, allowance }`. A message past their month or the
site's is refused `spent`, and its `extensions.limit` says whose month ran out, `member` or `site`.
With the member's month spent, `agent.offerings` names what would give them more.

---

## Saved conversations

A member can come back to a conversation another day. With `save: true`, `useAgent` keeps the
conversation on the engine as it goes, as the member's own: after each reply, what was said, and the
files they gave the agent. The member reads it, and so do the people who administer their
organization. Another member can't find it, and anyone else reads it only once it is shared with
them. A file kept with it is read by whoever holds the file's address. `useConversations()` lists
their conversations, latest first, each titled
with their first words until they rename it, and `resume(id)` reopens one where it ended:

```jsx
const agent = useAgent({ name: 'assistant', save: true, tools })
const { conversations, rename, remove } = useConversations()

conversations.map(({ id, title }) => <li key={id} onClick={() => agent.resume(id)}>{title}</li>)
```

A reopened conversation goes to the agent again exactly as it was first sent, its instructions and
tools included, which keeps what the agent reasoned before: a foundation that has changed its
instructions or its tools since then starts new conversations with them. The owner's changes work
the same way, for every conversation: one keeps the owner's instructions as they were when it began,
and a tool the owner stops offering is taken away from it before its next message. Your page gives
the tools' `run`s, as it does for a new conversation. `saved` says how the open conversation is
kept, and `saveError` why its last save failed: a save is tried again with the next reply. Saving
stops for a conversation that went on elsewhere, such as in another tab, and `saveStopped` says so:
the conversation goes on unsaved, and the member can reopen it to see where it stands.

## Several agents

A solution may offer more than one agent, such as one that helps instructors build courses and one
that helps students study. The owner turns each on, admits its members, chooses its tools, gives it
instructions and sets its monthly limit separately. The model key and the site's monthly limit are
shared by all of them. Declare each agent in a file of its own in `src/agents/`, named for the
agent, with the tools it may use:

```js
// src/agents/tutor.js
export default {
  label: 'Study helper',
  description: 'Helps a student understand a lesson.',
  tools: ['explain_lesson'],
}
```

- Names and files follow the rules of `src/tools/`. `label` and `description` are optional and are
  what the owner sees.
- `tools` names tools from `src/tools/`, and a tool may belong to several agents. The build refuses
  an agent that names a tool the foundation doesn't declare, and warns about a tool no agent lists.

A page names the agent it talks to, and each agent keeps its own saved conversations:

```jsx
const agent = useAgent({ agent: 'tutor', save: true, tools })
const { conversations } = useConversations({ agent: 'tutor' })
```

A foundation with no `src/agents/` has one agent, `default`, offering every tool, and a page that
names no agent talks to it. Once a foundation declares agents, it has those alone: a page that names
no agent talks to the one named `default`, if there is one, and an agent the foundation doesn't
declare reads as `absent`. A tool's `run` is told the agent it works for, `run(input, { agent })`,
`null` for `default`.

---

## A ready-made panel

`@uniweb/sdk/agent-panel` draws the whole conversation from what `useAgent` and `useConversations`
answer. It shows the member's saved conversations, and before the first message, a welcome and
messages they can send with a click. It draws the agent's words as rich text, and each tool's line,
with Confirm and Cancel for the work a tool holds. It says why a message failed, with Try again
where asking again may help, and it gives the box, which takes files too. It takes your site's
theme, light and dark, and every word it shows is yours.

Those words are content, as are all the words a section type draws itself: an author can change
them, and a site in several languages translates them with the page. Keep them in a data block the
type declares, with your foundation's words as its defaults:

```js
// sections/CourseDrafting/words.js — the panel's words, in your foundation's language
export default {
  placeholder: 'Ask about your course…',
  send: 'Send',
  stop: 'Stop',
  drafting: 'Drafting the course',
  // … and the panel's other words: the SDK's README lists them all, in English
}

// sections/CourseDrafting/meta.js
import WORDS from './words.js'
export default {
  data: { words: Object.fromEntries(Object.entries(WORDS).map(([key, text]) => [key, { type: 'string', default: text }])) },
}
```

What the panel shows before the first message is the section's own Markdown: a paragraph that
welcomes the member, and a list of messages they can send with a click.

```markdown
---
type: CourseDrafting
---

I turn your notes into a course, then change it until it's right.

- Draft a course from my notes
- What can I give you to work from?
```

```jsx
// sections/CourseDrafting/index.jsx
import { P, stripTags } from '@uniweb/kit'
import { useAgent, useConversations } from '@uniweb/sdk'
import { AgentPanel } from '@uniweb/sdk/agent-panel'
import WORDS from './words.js'

export default function CourseDrafting({ content }) {
  const words = { ...WORDS, ...content.data.words }
  // `instructions` and `tools` as in A page with the agent, above
  const agent = useAgent({ name: 'drafting', save: true, richText: true, instructions, tools })
  const conversations = useConversations()
  return (
    <AgentPanel
      agent={agent}
      conversations={conversations}
      words={{ ...words, tools: { draft_course: words.drafting } }}
      welcome={<P text={content.paragraphs} />}
      suggestions={(content.lists[0] ?? []).map((item) => stripTags(item.paragraphs[0]))}
    />
  )
}
```

Only the words a section holds are translated, so a section written without the block shows your
defaults in every language: `uniweb i18n words` names those sections, and `--write` writes the
block into each. The panel is drawn with kit's theme tokens. Your foundation's stylesheet imports
the panel's, which has Tailwind read the panel's files, and kit's `prose-tokens.css`, which draws
the agent's words:

```css
@import "@uniweb/kit/theme-tokens.css";
@import "@uniweb/kit/prose-tokens.css";
@import "@uniweb/sdk/agent-panel.css";
```

**Make it your app's where it needs to be.** `renderTool(turn, line)` adds to a tool's line or draws
it otherwise, by the tool's name: a link to what the tool made, or the problems your checks found
in a draft. `renderHeld(turn)` shows what the work a tool holds would do, above Confirm and Cancel.
The panel's parts are exported too, for a page that places them apart, such as the saved
conversations in a sidebar, or that draws one of them itself: `AgentTurns`, the conversation;
`AgentInput`, the box; and `AgentConversations`, the saved conversations.

---

## See also

- [Building a Solution](./building-a-solution.md) — the parts of a site that is also an app
- [The SDK](./the-sdk.md) — `@uniweb/sdk`, and the habits its components need
- **[`@uniweb/sdk`](https://www.npmjs.com/package/@uniweb/sdk)** — the SDK's own reference, in full
