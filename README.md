# Discord Messages Skills by Automations.app

![Independent community message skills cover by Automations.app](assets/cover.png)

**If these skills help, [please give this repository a star ⭐](https://github.com/email-marketing-skills-hub/discord-messages-skills).**

[Automations.app](https://automations.app/) · [Plugin documentation](https://github.com/email-marketing-skills-hub/discord-messages-skills#readme) · [Plugin support and issues](https://github.com/email-marketing-skills-hub/discord-messages-skills/issues) · [MIT License](LICENSE)

Independent writing skills developed by Automations.app for use with Discord. Not affiliated with, sponsored by, or endorsed by Discord. Draft channel messages, announcements, replies, forum posts, event reminders and community notices. 15 instruction-only skills; no account connection or sending.

Includes destination briefs, announcements, threads, forums, formatting, mentions, events, calendars, media, onboarding, moderation, feedback, corrections, reporting and approval handoffs.

Plan useful Discord community communications, draft for specific audiences, keep notifications controlled, schedule an editorial plan and prepare an approval-ready handoff. Unlike a general social content calendar, this pack focuses on channel-specific communication, threads, forums, community events and moderator-reviewed messaging.

## Use

Clone or download this repository. For Claude Code where supported:

```sh
git clone https://github.com/email-marketing-skills-hub/discord-messages-skills.git
claude --plugin-dir ./discord-messages-skills
```

Try `/discord-messages-skills:discord-announcement-writing`. Other [Agent Skills](https://agentskills.io/specification)-compatible hosts can load individual folders from `skills/` according to their own instructions.

These are Markdown-only instruction skills with examples, not a bot, API client, live integration, scheduler or network program. They never request credentials, execute a webhook, connect an account or take moderation action. Publication timing is a proposed plan rather than a scheduled delivery. A separate authorized workflow must verify the actual audience, permissions and capability.

Use public, authorized minimal/sanitized or fictional inputs. Do not share private invites, member identifiers, tokens, webhook URLs, screenshots containing sensitive information or content intended for other audiences. The pack itself sends no data anywhere; host processing and separately authorized tools follow their own terms. No offline-processing guarantee.

## Skills

| Skill | Use it for |
|---|---|
| [Message and destination brief](skills/discord-message-brief/SKILL.md) | Plan a Discord message for a specific server channel, thread, forum or announcement audience; choose format, purpose and review requirements. |
| [Server announcements and releases](skills/discord-announcement-writing/SKILL.md) | Write Discord community announcements, release notes, product updates and important notices using verified availability, impact and reader instructions. |
| [Channel replies and thread starters](skills/discord-channel-thread-replies/SKILL.md) | Draft concise in-context Discord replies, thread starters, Q&A prompts and topic redirects while preserving context and avoiding unwanted pings. |
| [Forum discussion and support posts](skills/discord-forum-post-design/SKILL.md) | Draft Discord forum post titles, first messages, useful tags and follow-up questions for organized community discussions and support. |
| [Message formatting and readability](skills/discord-message-formatting/SKILL.md) | Format Discord messages for mobile reading, headings, lists, quotations, code blocks, links and message splitting without introducing active ping markup. |
| [Mention and notification safety](skills/discord-mentions-review/SKILL.md) | Review Discord user, role and broadcast mention intentions; replace unwanted pings with plain text and prepare a precise notification approval record. |
| [Community events and reminder copy](skills/discord-community-event-promotions/SKILL.md) | Draft Discord event promotion, reminder, agenda, cancellation and attendance copy with exact time zones and verified access details. |
| [Editorial cadence and scheduling handoff](skills/discord-message-calendar/SKILL.md) | Plan a consent-safe Discord message calendar with suggested publication times, relevant channel choice, review gates, expiry and duplicate prevention. |
| [Media, links and embedded-message briefs](skills/discord-media-link-review/SKILL.md) | Prepare safe Discord attachment briefs, link cards, screenshots and wireframe-style rich message layouts with rights, visibility and accessibility checks. |
| [Welcome, pinned guides and community onboarding](skills/discord-welcome-and-pins/SKILL.md) | Draft welcoming Discord onboarding messages, channel guides, FAQs, evergreen pinned resources and community orientation copy. |
| [Moderation communication and escalation](skills/discord-moderator-message-templates/SKILL.md) | Prepare respectful moderator notices, rule reminders, support escalation drafts and correction messages without taking moderation actions. |
| [Community feedback and poll questions](skills/discord-feedback-poll-design/SKILL.md) | Design neutral Discord community feedback prompts, poll questions and interpretable follow-ups without coercion, identity collection or fake engagement. |
| [Status updates and corrections](skills/discord-status-and-corrections/SKILL.md) | Draft precise Discord incident/status messages, reschedule notices and corrections with dated facts and safe public/private boundaries. |
| [Community message reporting](skills/discord-community-reporting/SKILL.md) | Summarize authorized aggregate Discord community communication outcomes and suggest editorial improvements without member profiling or private scraping. |
| [Message safety and approval handoff](skills/discord-message-approval-handoff/SKILL.md) | Preflight a Discord draft for exact destination, permissions, audience, copy, links, media, notification scope, approval and unresolved delivery risks. |

## Try it

> Draft a community event announcement, a short reminder, and a private moderator note from my approved brief. Show me the suggested destinations and timing, check for unintended notifications, and don't send anything.

> Rewrite this long message into a short channel update and a forum thread opener. Preserve the verified details and avoid active mentions.
 
> Prepare an outreach-free community event announcement and a one-day reminder draft, with the time zone, accessibility notes, and exact human approval checks. Do not schedule or post.
 
See the [fictional community message review](examples/community-message-review.md).

## External platform documentation (reference links only)

- [Announcement channels](https://support.discord.com/hc/en-us/articles/360032008192-Announcement-Channel-FAQ): announcement audiences and publication.
- [Forum channels](https://support.discord.com/hc/en-us/articles/6208479917079-Forum-Channels-FAQ): organized discussion and tags.
- [Scheduled events](https://support.discord.com/hc/en-us/articles/4409494125719-Scheduled-Events): event visibility and member interest.
- [Message documentation](https://docs.discord.com/developers/resources/message): current message and mention behavior.
- [Community Guidelines](https://discord.com/guidelines) and [Platform Manipulation Policy](https://discord.com/safety/platform-manipulation-policy-explainer): safety and authentic community behavior.

Developed and maintained by Automations.app. Discord is identified only to describe the messaging context for these writing skills. The external documentation links above point to materials published by Discord, not resources provided or controlled by Automations.app. This software is independent, not affiliated with, sponsored by, or endorsed by Discord. It does not connect to Discord or publish messages. For product or security questions about this pack, use the Automations.app website or repository Issues.
