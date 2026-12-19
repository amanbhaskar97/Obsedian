<!--

  GitHub profile README, styled after the portfolio's two "worlds":

  the book (contents page, chapters, cloth/foil/ribbon colours) and the editor (files as code).

  To use it: create a public repo named exactly like your GitHub username, and save this as README.md there.

  Replace every sample value (name, links, projects, dates) with your own.

-->

  

<div align="center">

  

<img src="https://img.shields.io/badge/-A%20Developer's%20Notebook-1f4d4a?style=for-the-badge" alt="A Developer's Notebook" />

  

# Ira Venn

  

**Full-stack developer in Pune, India**

  

*I build the software people lean on when the numbers have to be right.*

  

<img src="https://img.shields.io/badge/Open%20to%20full--time%20roles-from%20March%202027-a81e2b?style=flat-square" alt="Open to full-time roles from March 2027" />

  

[![Portfolio](https://img.shields.io/badge/Portfolio-f3dfa2?style=for-the-badge&logo=bookstack&logoColor=1f4d4a)](https://example.com)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-1f4d4a?style=for-the-badge&logo=linkedin&logoColor=f3dfa2)](https://example.com/linkedin)

[![Résumé](https://img.shields.io/badge/R%C3%A9sum%C3%A9-c9982e?style=for-the-badge&logo=readdotcv&logoColor=2a2118)](https://example.com/resume)

[![Email](https://img.shields.io/badge/Write%20to%20me-0078d4?style=for-the-badge&logo=maildotru&logoColor=white)](mailto:ira@example.com)

  

</div>

  

---

  

## Contents

  

| | Chapter | Page |

|:-:|:--|--:|

| **I** | [**About**](#about) | 3 |

| **II** | [**Selected work**](#selected-work) | 7 |

| | &emsp;[Ledgerline](#ledgerline) · *Finds the payment that doesn't match, and says why* | 8 |

| | &emsp;[Tidewatch](#tidewatch) · *One shared board for a harbour's berths and tides* | 10 |

| | &emsp;[Fieldnote](#fieldnote) · *Site inspections that survive a lost signal* | 12 |

| | &emsp;[Planreader](#planreader) · *Explains a slow SQL query in plain sentences* | 14 |

| **III** | [**Experience**](#experience) | 17 |

| **IV** | [**Skills**](#skills) | 21 |

| **V** | [**Contact**](#contact) | 25 |

  

---

  

## About

  

> I work across Java services and React interfaces, mostly on systems where a wrong answer is worse than a slow one: payments, schedules, inspections. I like being responsible for a feature from the database table to the button that uses it.

  

I started out fixing reports for an accounts team, sitting two desks from the people who read them. That is still how I prefer to work. I watch someone do the job first, then I write the code.

  

Away from work I restore second-hand books, which is slow, careful and mostly glue. It has made me better at refactoring.

  

```ts

// about.ts

export const principles = [

  {

    title: 'Make the wrong state hard to reach',

    body: 'Types, constraints and database rules catch more than code review does. I put the rule where it cannot be skipped.',

  },

  {

    title: 'Write the failure message first',

    body: "If I can't explain to a person what went wrong, I don't understand the feature yet.",

  },

  {

    title: 'Leave it easier to delete',

    body: 'Most code gets replaced. Small modules with plain edges make that a quiet afternoon instead of a project.',

  },

] as const

```

  

---

  

## Selected work

  

### Ledgerline

  

**Finds the payment that doesn't match, and says why** · 2025 · *Lead developer, team of three*

  

A reconciliation tool for small payment teams. It compares bank files with internal records every morning and leaves people with only the exceptions to look at.

  

**Outcome:** the morning check went from about three hours to twenty minutes, and auditors now use the match history directly.

  

![Java](https://img.shields.io/badge/Java-1f4d4a?style=flat-square&logo=openjdk&logoColor=f3dfa2)

![Spring Boot](https://img.shields.io/badge/Spring%20Boot-1f4d4a?style=flat-square&logo=springboot&logoColor=f3dfa2)

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-1f4d4a?style=flat-square&logo=postgresql&logoColor=f3dfa2)

![React](https://img.shields.io/badge/React-1f4d4a?style=flat-square&logo=react&logoColor=f3dfa2)

![TypeScript](https://img.shields.io/badge/TypeScript-1f4d4a?style=flat-square&logo=typescript&logoColor=f3dfa2)

&nbsp; [Repository →](https://example.com/ledgerline)

  

<details>

<summary><code>MatchPass.java</code></summary>

  

```java

/** Runs rules from strictest to loosest; the first hit wins. */

public Optional<Match> match(BankLine line, Ledger ledger) {

    for (MatchRule rule : rules) {

        List<Entry> found = rule.candidates(line, ledger);

  

        // Two candidates is a question for a person, not a guess.

        if (found.size() == 1) {

            return Optional.of(new Match(line, found.getFirst(), rule.name()));

        }

    }

    return Optional.empty();

}

```

  

</details>

  

### Tidewatch

  

**One shared board for a harbour's berths and tides** · 2024 · *Full-stack developer*

  

A live scheduling board that shows which vessels fit which berth at which tide. Harbour staff move a booking and everyone sees it at once.

  

**Outcome:** the whiteboard came down after the first month. Late arrivals are now replanned in one move instead of a round of calls.

  

![TypeScript](https://img.shields.io/badge/TypeScript-1f4d4a?style=flat-square&logo=typescript&logoColor=f3dfa2)

![React](https://img.shields.io/badge/React-1f4d4a?style=flat-square&logo=react&logoColor=f3dfa2)

![Node.js](https://img.shields.io/badge/Node.js-1f4d4a?style=flat-square&logo=nodedotjs&logoColor=f3dfa2)

![Redis](https://img.shields.io/badge/Redis-1f4d4a?style=flat-square&logo=redis&logoColor=f3dfa2)

![Docker](https://img.shields.io/badge/Docker-1f4d4a?style=flat-square&logo=docker&logoColor=f3dfa2)

&nbsp; [Repository →](https://example.com/tidewatch) · [Live demo →](https://example.com/tidewatch-demo)

  

<details>

<summary><code>clearance.ts</code></summary>

  

```ts

/** Minutes in a slot where the vessel would touch bottom. */

export function unsafeMinutes(slot: Slot, vessel: Vessel, tide: TideCurve) {

  const needed = vessel.draught + SAFETY_MARGIN_M;

  

  return tide

    .between(slot.start, slot.end)

    .filter((point) => slot.berth.depth + point.height < needed)

    .map((point) => point.minute);

}

```

  

</details>

  

### Fieldnote

  

**Site inspections that survive a lost signal** · 2023 · *Frontend developer*

  

An offline-first inspection app for building surveyors. Photos, notes and signatures are saved on the device and sent when a connection returns.

  

**Outcome:** paper backups stopped within two weeks. No inspection has been lost since release.

  

![React](https://img.shields.io/badge/React-1f4d4a?style=flat-square&logo=react&logoColor=f3dfa2)

![TypeScript](https://img.shields.io/badge/TypeScript-1f4d4a?style=flat-square&logo=typescript&logoColor=f3dfa2)

![SQLite](https://img.shields.io/badge/SQLite-1f4d4a?style=flat-square&logo=sqlite&logoColor=f3dfa2)

![GraphQL](https://img.shields.io/badge/GraphQL-1f4d4a?style=flat-square&logo=graphql&logoColor=f3dfa2)

&nbsp; [Repository →](https://example.com/fieldnote)

  

<details>

<summary><code>useOutbox.tsx</code></summary>

  

```tsx

export function useOutbox() {

  const online = useOnline();

  const pending = useLiveQuery(() => db.outbox.orderBy("createdAt"));

  

  useEffect(() => {

    if (!online || pending.length === 0) return;

    // One at a time: order matters more than speed here.

    void sendNext(pending[0]);

  }, [online, pending]);

  

  return { waiting: pending.length, online };

}

```

  

</details>

  

### Planreader

  

**Explains a slow SQL query in plain sentences** · 2023 · *Author, open source*

  

A command-line tool that reads a PostgreSQL query plan and describes the slowest step, the likely cause and what to try next.

  

**Outcome:** I wrote it for my own team. It now runs in our pull request checks and flags queries before they reach production.

  

![Python](https://img.shields.io/badge/Python-1f4d4a?style=flat-square&logo=python&logoColor=f3dfa2)

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-1f4d4a?style=flat-square&logo=postgresql&logoColor=f3dfa2)

![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-1f4d4a?style=flat-square&logo=githubactions&logoColor=f3dfa2)

&nbsp; [Repository →](https://example.com/planreader)

  

<details>

<summary><code>explain.py</code></summary>

  

```python

def own_time(node: Node) -> float:

    """Time spent in this step, without its children."""

    return node.total_ms - sum(child.total_ms for child in node.children)

  
  

def slowest(plan: Node) -> Finding:

    step = max(plan.walk(), key=own_time)

    if step.is_seq_scan and step.rows_removed > step.rows * 10:

        return Finding(step, "Reads far more rows than it keeps. Try an index.")

    return Finding(step, describe(step))

```

  

</details>

  

---

  

## Experience

  

```text

$ git log --career

  

* 2024 – Present   Senior software developer · Northgate Payments

|   I own the reconciliation and settlement services, and the screens

|   the operations team uses with them.

|   - Led the Ledgerline rebuild from first interview to daily use.

|   - Split settlement out of a shared codebase, so it ships on its own schedule.

|   - Mentor two developers and run the weekly design review.

|

* 2021 – 2024      Full-stack developer · Harbour & Field

|   A small studio building tools for people who don't work at desks.

|   I worked on Tidewatch and Fieldnote.

|   - Built the offline sync used across three client apps.

|   - Set up the shared component library and its accessibility checks.

|   - Ran on-site research days with harbour staff and surveyors.

|

* 2019 – 2021      Software developer · Kestrel Accounts

    My first developer job, on internal reporting tools for an accounts team.

    - Replaced nightly spreadsheet exports with live reports.

    - Wrote the first automated tests the reporting system had.

```

  

---

  

## Skills

  

| Group | Tools | Notes |

|:--|:--|:--|

| **Languages** | ![Java](https://img.shields.io/badge/Java-1f4d4a?style=flat-square&logo=openjdk&logoColor=f3dfa2) | Services and batch work, daily since 2019 |

| | ![TypeScript](https://img.shields.io/badge/TypeScript-1f4d4a?style=flat-square&logo=typescript&logoColor=f3dfa2) | My default for anything in a browser |

| | ![Python](https://img.shields.io/badge/Python-1f4d4a?style=flat-square&logo=python&logoColor=f3dfa2) | Tools, scripts and data clean-up |

| **Interface** | ![React](https://img.shields.io/badge/React-1f4d4a?style=flat-square&logo=react&logoColor=f3dfa2) | Component design, performance, accessibility |

| | ![Redux](https://img.shields.io/badge/Redux-1f4d4a?style=flat-square&logo=redux&logoColor=f3dfa2) | For client state that outlives a page |

| | ![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-1f4d4a?style=flat-square&logo=tailwindcss&logoColor=f3dfa2) | Design tokens and layout |

| **Services and data** | ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-1f4d4a?style=flat-square&logo=springboot&logoColor=f3dfa2) | REST APIs, scheduling, security |

| | ![Node.js](https://img.shields.io/badge/Node.js-1f4d4a?style=flat-square&logo=nodedotjs&logoColor=f3dfa2) | Real-time services |

| | ![GraphQL](https://img.shields.io/badge/GraphQL-1f4d4a?style=flat-square&logo=graphql&logoColor=f3dfa2) | Where clients need different shapes |

| | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-1f4d4a?style=flat-square&logo=postgresql&logoColor=f3dfa2) | Schema design and query tuning |

| | ![SQLite](https://img.shields.io/badge/SQLite-1f4d4a?style=flat-square&logo=sqlite&logoColor=f3dfa2) | On-device storage |

| | ![Redis](https://img.shields.io/badge/Redis-1f4d4a?style=flat-square&logo=redis&logoColor=f3dfa2) | Caching and publish/subscribe |

| **Delivery** | ![Docker](https://img.shields.io/badge/Docker-1f4d4a?style=flat-square&logo=docker&logoColor=f3dfa2) | Same environment everywhere |

| | ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-1f4d4a?style=flat-square&logo=githubactions&logoColor=f3dfa2) | Build, test and release |

| | ![Git](https://img.shields.io/badge/Git-1f4d4a?style=flat-square&logo=git&logoColor=f3dfa2) | Small commits, clear messages |

  

---

  

## Contact

  

```ts

// contact.ts

export const contact = {

  email: 'ira@example.com',

  location: 'Pune, India',

  availability: 'Open to full-time roles from March 2027',

  github: 'https://example.com/github',

  linkedin: 'https://example.com/linkedin',

}

```

  

<div align="center">

  

**[Write to me](mailto:ira@example.com)** · **[Read the full notebook](https://example.com)**

  

<sub>Set in Literata and Cascadia Code. Bound in teal cloth, with a red ribbon.</sub>

  

</div>