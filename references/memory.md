# Memory of Earlier Calls

A **memory** tells the bot what happened on earlier calls with the same contact, and which
meetings they have. It is a separate object (Teach Your Bot → Memory). An Intro picks one;
the platform then adds the memory's text to the **end** of the finished prompt.

Nothing in the Voice Prompt or the Intro body refers to it: there is no `{memory}`
variable. Never write one.

## When it applies

| Call | Gets the memory |
| --- | --- |
| Outbound phone call | Yes |
| Inbound phone call | Yes |
| Web call | Never. The visitor's phone or email is not verified, so it could be someone else's history |
| Contact with no call that counts and no meeting | No. Nothing is added, not even the heading |
| Intro with no memory picked | No. This is the default |

So a script cannot assume the memory is there. Write the Intro so it works on a first
call, and let the memory's own text say what to do with earlier answers.

## Set it up over MCP

Two tools: `tenant_ai_memories` (read) and `tenant_ai_memories_update` (write). The write
handshake is the one in `platform-mcp.md`; the confirmation string is
`APPLY_TENANT_AI_MEMORIES_UPDATE`.

1. **Create it.** `tenant_ai_memories_update`, `preview_update` then `apply_update`. Only
   `name` is required; everything else starts from the defaults below. A memory does
   nothing until an Intro uses it.
2. **Check it on a real contact.** `tenant_ai_memories`, action `preview_contact` with
   `id`, `contact_id` and optionally `direction`. It returns the exact text the bot would
   get, and for every call or meeting left out, the reason (`Too old (N days)`,
   `Nobody answered`, `Empty summary`, `Over the limit (N calls)`). Pick a contact with
   earlier answered calls, or the preview is empty.
3. **Attach it.** Set `ai_memory_id` on the Intro (`tenant_ai_intros_update`). Setting it
   back to null removes the memory from that Intro.

`tenant_ai_call_context_preview` does not show the memory text. It only notes that a
memory is added and how many calls and meetings it uses. Use `preview_contact` to read it.

A memory is **shared**: changing one changes it for every Intro that uses it, and
deleting one puts those Intros back to no memory. `delete` without the confirmation
deletes nothing and names the Intros it would affect. Read that list to the user first.

## Settings

| Field | What it does | Default | Range |
| --- | --- | --- | --- |
| `calls_count` | How many of the latest calls to use | 3 | 1 to 5 |
| `max_age_days` | Calls and past meetings older than this are ignored | 90 | 1 to 365 |
| `answered_only` | Use only calls a person answered | on | |
| `memory_text` | Written once. Places the two lists with `{calls}` and `{meetings}` | below | |
| `call_text` | Written once per call | below | |
| `meeting_text` | Written once per meeting | below | |
| `memory_text_inbound`, `call_text_inbound`, `meeting_text_inbound` | Wording for inbound calls. Null means the same as outbound | null | |

## Variables

These work only inside the three memory texts, nowhere else.

| Text | Variables |
| --- | --- |
| `memory_text` | `{calls}`, `{meetings}` |
| `call_text` | `{call_date}`, `{days_ago}`, `{duration}`, `{tag}`, `{summary}`, `{qna}`, `{transcript}` |
| `meeting_text` | `{meeting_title}`, `{meeting_date}`, `{meeting_duration}`, `{meeting_status}`, `{meeting_assigned_to}` |

- `{qna}` is one `Q: … A: …` line per answered question of the Intro.
- `{transcript}` is filled for the **newest call only**, and only its last part. On older
  calls it is empty. It is long: leave it out unless the summary and answers are not enough.
- `{meetings}` lists at most 3 meetings: upcoming ones first, then the latest past ones
  inside `max_age_days`. Cancelled and closed meetings are left out. A past meeting with
  no recorded attendance reads `Booked (date has passed)`.
- A list with nothing in it is left out together with its label line.
- Card numbers, security codes and credit scores written in digits arrive as `[masked]`.
  Numbers spelled out in words are not masked.

## The default texts

`memory_text`:

```
## Earlier calls and meetings with this contact
Do not ask again what they already answered on an earlier call. Do not read this section aloud.

{calls}

Meetings with this contact:
{meetings}

If the contact corrects something from an earlier call, use the new answer.
```

`call_text`:

```
Call on {call_date} ({days_ago} days ago, {duration}). Tag: {tag}.
Summary: {summary}
Questions and answers:
{qna}
```

`meeting_text`:

```
"{meeting_title}" on {meeting_date} ({meeting_duration}) with {meeting_assigned_to}. Status: {meeting_status}.
```

## Writing the texts

- **Keep the two instructions of the default** unless the user asks otherwise: do not ask
  again, and do not read the section aloud. Without the first the bot repeats the whole
  qualification; without the second it may recite the summary to the lead.
- **Say what to do, not only what is known.** The memory is data at the end of a long
  prompt. A line such as "If they already answered a qualifying question, confirm it in
  one short sentence and go to the next one" is what changes the call.
- **Inbound needs its own wording when the flows differ.** On an inbound call the lead is
  calling back, often about the earlier call. Set `memory_text_inbound` only then; leave
  it null when one wording fits both.
- **Keep it short.** Start with 3 calls and no transcript. Every call adds its summary and
  answers to every prompt of that Intro.
- **Do not copy rules from the Voice Prompt into it.** The memory text is for the earlier
  calls only.
- **A callback Intro is the first place to use one.** An Intro tagged `SCHEDULED_CALLBACK`
  or `TRANSFERRED_DROPPED` (`platform-mcp.md`, Intro tags) always follows an earlier call.

## Checks before finishing

1. `preview_contact` on a contact with earlier calls returns the text you expect, for
   `outbound` and, when inbound wording is set, for `inbound`.
2. The Intro's `ai_memory_id` is the memory you edited.
3. The user knows which other Intros share that memory.
