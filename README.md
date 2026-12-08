# Aisle Planner API integration and MCP server: connect Aisle Planner to ChatGPT, Claude and any AI agent

**Aisle Planner API integration and MCP server by Cotlet.dev: yes, Claude, ChatGPT and other AI agents can work in your Aisle Planner account.** Aisle Planner has no official MCP server and no ChatGPT or Claude app (its only integrations are Zapier and AP Connect for email and calendar) (checked 28 Nov 2026). Cotlet.dev connects your own signed-in Aisle Planner account to any AI agent, so you ask in plain words and the AI helps you find unsigned proposals and contracts, list payments due and overdue, chase open questionnaires, list leads nobody answered, check budgets and timelines.

## What you can ask

> List every lead from the last 30 days with no reply from me, with the date, the event type and the source. Draft a first answer for each. Send nothing yet.

> List proposals and contracts sent in the last 21 days that are not signed, with the client, the event date and the days waiting, and draft a reminder for each. Send nothing yet.

> Show invoices and payment due dates for the next 30 days and the ones overdue, per client, and draft a friendly reminder for each overdue one. Send nothing yet.

> Take my default checklist template, compare it with the project of the wedding on 12 September and list tasks I should add or remove for that couple (cultural ceremony, venue rules). Change nothing.

> List weddings in the next 60 days where a questionnaire was sent and is not completed, who still owes an answer and draft a reminder for each. Send nothing yet.

## What wedding planners, coordinators, florists, caterers and venue managers who run their business in Aisle Planner Pro ask their AI to do in Aisle Planner

From wedding planners, coordinators, florists, caterers and venue managers who run their business in Aisle Planner Pro' posts on Reddit, forums, review sites and the Aisle Planner help center (checked 28 Nov 2026).

| Job | Ask your AI | Make it repeat |
|---|---|---|
| Leads that nobody answered yet | "List every lead from the last 30 days with no reply from me, with the date, the event type and the source. Draft a first answer for each. Send nothing yet." | Daily |
| Proposals and contracts not signed | "List proposals and contracts sent in the last 21 days that are not signed, with the client, the event date and the days waiting, and draft a reminder for each. Send nothing yet." | Weekly |
| Payments due this month | "Show invoices and payment due dates for the next 30 days and the ones overdue, per client, and draft a friendly reminder for each overdue one. Send nothing yet." | Weekly |
| A tailored checklist for each couple | "Take my default checklist template, compare it with the project of the wedding on 12 September and list tasks I should add or remove for that couple (cultural ceremony, venue rules). Change nothing." | When you ask |
| Questionnaires still not filled in | "List weddings in the next 60 days where a questionnaire was sent and is not completed, who still owes an answer and draft a reminder for each. Send nothing yet." | Weekly |
| Vendor invoices and budget versus real spend | "For the wedding on 12 September compare the budget with vendor contracts and invoices, list vendors with an unpaid or missing invoice and the total over budget." | When you ask |
| Wedding day run sheet check | "Read the wedding day timeline for Saturday and flag overlaps, missing owner or missing vendor phone number, then give me a one page run sheet." | When you ask |
| Payments report for my bookkeeper | "Give me online and manual payments received last month by client with the invoice number, ready to paste into my accounting sheet." | Your own endpoint, called from a sheet or n8n |

Your AI asks you before it sends, books, replies or changes anything. Payments stay in your hands.

## Aisle Planner API

Aisle Planner has no public API with a key; the help center lists only the Zapier integration and AP Connect (checked 28 Nov 2026). With Cotlet.dev you build your own Aisle Planner API: show your AI agent a job once in your signed-in Aisle Planner account, save it as an endpoint and call it from n8n, Make, Zapier or your own code. How it works: https://cotlet.dev/integrations/api/aisleplanner

Endpoints you can build in a few minutes (none of them exists until you build it):

- `new-leads`: Leads from the last N days with the source and no reply yet
- `overdue-invoices`: Invoices overdue by client with the amount and the days late
- `payments-by-month`: Online and manual payments of a month with the invoice number
- `unsigned-proposals`: Proposals and contracts sent and not signed after N days
- `open-questionnaires`: Weddings with a questionnaire sent and not completed
- `reminder-drafts`: Prepare a reminder for one client after your OK

Call one with your Cotlet API key: `POST https://cotlet.dev/api/v1/custom/new-leads`. One call runs up to 90 seconds, writes wait for your OK, payments are blocked.

## Connect in 2 minutes

Get your API key at https://cotlet.dev/app and export it as `COTLET_API_KEY`.

### Claude Code

```bash
claude mcp add --transport http cotlet https://cotlet.dev/mcp/v1 --header "Authorization: Bearer $COTLET_API_KEY"
```

### ChatGPT

Settings → Apps → add connector URL `https://cotlet.dev/mcp/v1`, then sign in with Cotlet.dev. No API key needed.

### Cursor

Copy `.cursor/mcp.json` from this repo into your project:

```json
{
  "mcpServers": {
    "cotlet": {
      "url": "https://cotlet.dev/mcp/v1",
      "headers": {
        "Authorization": "Bearer ${COTLET_API_KEY}"
      }
    }
  }
}
```

## Run it locally (stdio)

This repo is a real MCP server. It speaks MCP over stdio, lists its Aisle Planner tools without any key, and forwards every tool call to the hosted Cotlet.dev server. The hosted URL above stays the recommended way. Use this when your client only starts local servers.

```json
{"mcpServers":{"aisleplanner":{"command":"uvx","args":["aisleplanner-mcp"],"env":{"COTLET_API_KEY":"your-key"}}}}
```

Or with Docker:

```bash
docker build -t aisleplanner-mcp .
docker run -i --rm -e COTLET_API_KEY aisleplanner-mcp
```

Tools: `aisleplanner_guide`, `aisleplanner_status`, `aisleplanner_open`, `aisleplanner_read`, `aisleplanner_click`, `aisleplanner_type`, `aisleplanner_close`. Without `COTLET_API_KEY` a tool call answers: "Set COTLET_API_KEY. Get a key at https://cotlet.dev/app".

## Command line

Python 3.10+, nothing else to install. From PyPI:

```bash
pip install aisleplanner-mcp        # or run it once: uvx aisleplanner-mcp connect
aisleplanner-mcp connect
```

Or straight from this repo:

```bash
export COTLET_API_KEY="your-key"
python3 aisleplanner_agent.py connect   # ready config for Claude Code, Cursor, ChatGPT
python3 aisleplanner_agent.py status    # is Aisle Planner ready in your Cotlet.dev account
python3 aisleplanner_agent.py guide     # Aisle Planner screens and sign-in link
python3 aisleplanner_agent.py read      # open Aisle Planner, read the page, close the browser
python3 aisleplanner_agent.py tools     # list Cotlet.dev tools
python3 aisleplanner_agent.py serve     # start the stdio MCP server (same as no argument)
```

## What you can ask your AI to do in Aisle Planner

These are real jobs Aisle Planner users asked about. Cotlet lets ChatGPT, Claude or any MCP client do them in your own signed-in Aisle Planner account.

### Leads and proposals

#### Can AI list the leads nobody answered yet in Aisle Planner and draft a first reply for each?

Yes. Aisle Planner has a Sales workflow that keeps you on task, and its Zapier integration can react to a new lead. With Cotlet, ChatGPT or Claude reads your Leads in your signed-in account, lists the ones with no reply and drafts an answer for each. Nothing is sent until you say yes.

Ask your agent: "List every Aisle Planner lead from the last 30 days with no reply from me, with the date, event type and source, and draft a first answer for each."

As an API endpoint: Yes. Do the check once with your agent in Cotlet and save it as an endpoint, then call it every morning from n8n, Make, Zapier or a script.

#### Can AI find proposals and contracts not signed yet in Aisle Planner and draft a reminder for each client?

Yes. With Cotlet, ChatGPT or Claude opens the proposals and contracts of your projects in your signed-in Aisle Planner account, lists the ones not signed with the client, the event date and the days waiting, and drafts a reminder for each. Nothing is sent until you say yes.

Ask your agent: "List Aisle Planner proposals and contracts sent in the last 21 days that are not signed, with client, event date and days waiting, and draft a reminder for each."

As an API endpoint: Yes. Save the unsigned list as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier.

#### Can ChatGPT or Claude prepare Aisle Planner proposals and invoices for me to send?

Yes. With Cotlet, your agent fills in a proposal or an invoice in your signed-in Aisle Planner account from your template and sends it to your client. Payments stay blocked. Nothing is sent until you say yes to the action once. After that it sends on its own, within a daily limit.

Ask your agent: "Prepare an Aisle Planner proposal for this couple from my template and show it to me. Do not send it."

### Invoices and payments

#### Can AI show me the payments due this month in Aisle Planner and remind clients who are late?

Yes. With Cotlet, ChatGPT or Claude reads the invoices in your signed-in Aisle Planner account, lists payment due dates for the next 30 days and the overdue ones per client, and drafts a friendly reminder for each late one. Nothing is sent until you say yes.

Ask your agent: "Show Aisle Planner invoices due in the next 30 days and the overdue ones, per client, and draft a friendly reminder for each overdue one."

As an API endpoint: Yes. Save the overdue invoice list as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier.

#### Can AI put together my Aisle Planner payments report for my bookkeeper?

Yes. Aisle Planner Pro downloads monthly and annual payment reports as .xlsx files, one for online payments and one for payments entered by hand. With Cotlet, your agent reads both for last month and gives you one table by client with the invoice number. Nothing changes in Aisle Planner.

Ask your agent: "Give me the online and manual payments received last month in Aisle Planner by client with the invoice number, ready to paste into my accounting sheet."

As an API endpoint: Yes. Save the monthly payments table as an endpoint in Cotlet and call it on the first of each month from n8n, Make, Zapier or a script.

#### Can AI compare my Aisle Planner budget with vendor invoices and show what is unpaid or over budget?

Yes. Aisle Planner tracks vendor invoices next to the Budget Manager. With Cotlet, your agent reads the budget, the vendor contracts and the invoices of one wedding in your signed-in account, lists vendors with an unpaid or missing invoice and gives the total over budget. Nothing changes.

Ask your agent: "For the Aisle Planner wedding on 12 September compare the budget with vendor contracts and invoices, list vendors with an unpaid or missing invoice and the total over budget."

As an API endpoint: Yes. Save the budget check as an endpoint in Cotlet and call it from n8n, Make or a script before each wedding.

### Checklists and questionnaires

#### Can AI compare my default checklist with a wedding in Aisle Planner and suggest tasks to add or remove?

Yes. Aisle Planner keeps checklist templates and project tasks. With Cotlet, ChatGPT or Claude reads your default template and the project of one wedding in your signed-in account, then lists tasks to add or remove for that couple. It changes nothing until you say yes.

Ask your agent: "Compare my default Aisle Planner checklist template with the wedding on 12 September and list tasks to add or remove for a cultural ceremony and the venue rules. Change nothing."

#### Can AI list the questionnaires couples have not filled in Aisle Planner and remind them?

Yes. With Cotlet, ChatGPT or Claude opens the questionnaires you sent from your signed-in Aisle Planner account, lists weddings in the next 60 days where one is not completed and who still owes an answer, and drafts a reminder for each. Nothing is sent until you say yes.

Ask your agent: "List Aisle Planner weddings in the next 60 days where a questionnaire was sent and is not completed, who still owes an answer, and draft a reminder for each."

As an API endpoint: Yes. Save the open questionnaire list as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier.

### Wedding day

#### Can AI check my wedding day timeline in Aisle Planner and give me a one page run sheet?

Yes. With Cotlet, ChatGPT or Claude reads the timeline of the wedding in your signed-in Aisle Planner account and the vendors in your contact library. It flags overlaps, a missing owner or a missing vendor phone number and gives you a one page run sheet. Nothing changes in Aisle Planner.

Ask your agent: "Read the Aisle Planner timeline for Saturday's wedding, flag overlaps, missing owner or missing vendor phone number, then give me a one page run sheet."

## Questions from Aisle Planner users

**Does Aisle Planner have an API?**

Aisle Planner has no public API with a key; the help center lists only the Zapier integration and AP Connect (checked 28 Nov 2026). With Cotlet.dev you build your own Aisle Planner API on your signed-in account and call it from n8n, Make or your own code: https://cotlet.dev/integrations/api/aisleplanner

**How do I connect Aisle Planner to ChatGPT?**

Add Cotlet.dev as an app in ChatGPT (Settings → Apps, connector URL `https://cotlet.dev/mcp/v1`), sign in to Aisle Planner once in your Cotlet.dev Cloud Browser, and ask ChatGPT in plain words. No code and no Aisle Planner API key.

**Is there a way to use Claude with Aisle Planner?**

Yes. In Claude Code run the one-line `claude mcp add` command above; in the Claude app add `https://cotlet.dev/mcp/v1` as a custom connector. Claude then works in your own Aisle Planner account.

**Is there a Aisle Planner MCP server?**

Aisle Planner has no official MCP server for your account. Cotlet.dev is a hosted MCP server that works in your own Aisle Planner account for you, with Claude, ChatGPT, Cursor, Codex, n8n, Make and Zapier.

**Does Aisle Planner have an API or MCP server I can use for my planning business?**

Aisle Planner has no official MCP server and no public API with a key. Its only automation is Zapier, plus AP Connect for email and calendar (checked 28 Nov 2026). Cotlet.dev works in your Aisle Planner Pro account in a browser, with no key.

**Can ChatGPT or Claude send my Aisle Planner proposals and invoices?**

It prepares them and shows them to you. Anything that reaches a client waits for your approval, and payments stay blocked.

## Find it on

- [Aisle Planner on Cotlet.dev](https://cotlet.dev/integrations/mcp/aisleplanner?utm_source=github&utm_medium=readme&utm_campaign=aisleplanner&utm_content=find)
- [PyPI package aisleplanner-mcp](https://pypi.org/project/aisleplanner-mcp/)
- [Odel](https://odel.app/modules/cotlet/aisleplanner)
- [mcpbeat](https://mcpbeat.com/mcp-servers/cotlet/aisleplanner/)

## Also works with

- [Mangomint MCP](https://github.com/cotlet-connect/mangomint-mcp)
- [Wanderlog MCP](https://github.com/cotlet-connect/wanderlog-mcp)
- [SmugMug MCP](https://github.com/cotlet-connect/smugmug-mcp)
- [Garmin Connect MCP](https://github.com/cotlet-connect/garmin-mcp)
- [Housecall Pro MCP](https://github.com/cotlet-connect/housecall-pro-mcp)
- [Medium MCP](https://github.com/cotlet-connect/medium-mcp)
- [Crexi MCP](https://github.com/cotlet-connect/crexi-mcp)
- [DistroKid MCP](https://github.com/cotlet-connect/distrokid-mcp)
- [LinkedIn MCP](https://github.com/cotlet-connect/linkedin-mcp)
- [EstimateOne MCP](https://github.com/cotlet-connect/estimateone-mcp)
- [Google Search Console MCP](https://github.com/cotlet-connect/google-search-console-mcp)
- [Lichess MCP](https://github.com/cotlet-connect/lichess-mcp)
- [Strava MCP](https://github.com/cotlet-connect/strava-mcp)
- [StreamElements MCP](https://github.com/cotlet-connect/streamelements-mcp)
- [Meetup MCP](https://github.com/cotlet-connect/meetup-mcp)
- [AccuRanker MCP](https://github.com/cotlet-connect/accuranker-mcp)
- [GetYourGuide MCP](https://github.com/cotlet-connect/getyourguide-mcp)
- [Idealista MCP](https://github.com/cotlet-connect/idealista-mcp)
- [Riverside MCP](https://github.com/cotlet-connect/riverside-mcp)
- [Udemy MCP](https://github.com/cotlet-connect/udemy-mcp)
- [Faire MCP](https://github.com/cotlet-connect/faire-mcp)
- [Teachable MCP](https://github.com/cotlet-connect/teachable-mcp)
- [Vagaro MCP](https://github.com/cotlet-connect/vagaro-mcp)
- [Buildertrend MCP](https://github.com/cotlet-connect/buildertrend-mcp)
- [Zoopla MCP](https://github.com/cotlet-connect/zoopla-mcp)
- [Dribbble MCP](https://github.com/cotlet-connect/dribbble-mcp)
- [Hostelworld MCP](https://github.com/cotlet-connect/hostelworld-mcp)
- [Mashvisor MCP](https://github.com/cotlet-connect/mashvisor-mcp)
- [Rent Manager MCP](https://github.com/cotlet-connect/rent-manager-mcp)
- [ThriveCart MCP](https://github.com/cotlet-connect/thrivecart-mcp)
- [Fresha MCP](https://github.com/cotlet-connect/fresha-mcp)
- [Booksy MCP](https://github.com/cotlet-connect/booksy-mcp)
- [BookingKoala MCP](https://github.com/cotlet-connect/bookingkoala-mcp)
- [Milanote MCP](https://github.com/cotlet-connect/milanote-mcp)
- [Partiful MCP](https://github.com/cotlet-connect/partiful-mcp)
- [Contractor Foreman MCP](https://github.com/cotlet-connect/contractor-foreman-mcp)
- [Pixieset MCP](https://github.com/cotlet-connect/pixieset-mcp)
- [GlossGenius MCP](https://github.com/cotlet-connect/glossgenius-mcp)
- [ZenMaid MCP](https://github.com/cotlet-connect/zenmaid-mcp)
- [AroFlo MCP](https://github.com/cotlet-connect/aroflo-mcp)
- [Simpro MCP](https://github.com/cotlet-connect/simpro-mcp)
- [Workiz MCP](https://github.com/cotlet-connect/workiz-mcp)
- [Kickserv MCP](https://github.com/cotlet-connect/kickserv-mcp)
- [Service Autopilot MCP](https://github.com/cotlet-connect/service-autopilot-mcp)
- [Mindbody MCP](https://github.com/cotlet-connect/mindbody-mcp)
- [DaySmart MCP](https://github.com/cotlet-connect/daysmart-mcp)
- [Acuity Scheduling MCP](https://github.com/cotlet-connect/acuity-scheduling-mcp)
- [Jane App MCP](https://github.com/cotlet-connect/jane-app-mcp)
- [FieldEdge MCP](https://github.com/cotlet-connect/fieldedge-mcp)
- [Phorest MCP](https://github.com/cotlet-connect/phorest-mcp)
- [DINGG MCP](https://github.com/cotlet-connect/dingg-mcp)
- [Invoice Simple MCP](https://github.com/cotlet-connect/invoice-simple-mcp)
- [PhotoShelter MCP](https://github.com/cotlet-connect/photoshelter-mcp)
- [RazorSync MCP](https://github.com/cotlet-connect/razorsync-mcp)
- [ShootProof MCP](https://github.com/cotlet-connect/shootproof-mcp)
- [Invoice2go MCP](https://github.com/cotlet-connect/invoice2go-mcp)
- [Appointy MCP](https://github.com/cotlet-connect/appointy-mcp)
- [Contractor+ MCP](https://github.com/cotlet-connect/contractor-plus-mcp)
- [Petpooja MCP](https://github.com/cotlet-connect/petpooja-mcp)
- [Teachers Pay Teachers MCP](https://github.com/cotlet-connect/teachers-pay-teachers-mcp)
- [Bloom MCP](https://github.com/cotlet-connect/bloom-mcp)
- [hipages MCP](https://github.com/cotlet-connect/hipages-mcp)
- [ServiceSeeking MCP](https://github.com/cotlet-connect/serviceseeking-mcp)
- [MyJobQuote MCP](https://github.com/cotlet-connect/myjobquote-mcp)
- [MyBuilder MCP](https://github.com/cotlet-connect/mybuilder-mcp)
- [Yelp for Business MCP](https://github.com/cotlet-connect/yelp-for-business-mcp)
- [Rosie MCP](https://github.com/cotlet-connect/rosie-mcp)
- [Roofr MCP](https://github.com/cotlet-connect/roofr-mcp)
- [FieldPulse MCP](https://github.com/cotlet-connect/fieldpulse-mcp)
- [YourTradebase MCP](https://github.com/cotlet-connect/yourtradebase-mcp)
- [JobNimbus MCP](https://github.com/cotlet-connect/jobnimbus-mcp)
- [Ascora MCP](https://github.com/cotlet-connect/ascora-mcp)
- [eLocal MCP](https://github.com/cotlet-connect/elocal-mcp)
- [Alto MCP](https://github.com/cotlet-connect/alto-mcp)
- [Rightmove Plus MCP](https://github.com/cotlet-connect/rightmove-plus-mcp)
- [TurboTenant MCP](https://github.com/cotlet-connect/turbotenant-mcp)
- [Innago MCP](https://github.com/cotlet-connect/innago-mcp)
- [Property Finder MCP](https://github.com/cotlet-connect/property-finder-mcp)
- [LoopNet MCP](https://github.com/cotlet-connect/loopnet-mcp)
- [Dotloop MCP](https://github.com/cotlet-connect/dotloop-mcp)
- [SkySlope MCP](https://github.com/cotlet-connect/skyslope-mcp)
- [ShowingTime MCP](https://github.com/cotlet-connect/showingtime-mcp)
- [connectMLS MCP](https://github.com/cotlet-connect/connectmls-mcp)
- [WebPT MCP](https://github.com/cotlet-connect/webpt-mcp)
- [Tebra MCP](https://github.com/cotlet-connect/tebra-mcp)
- [ChiroTouch MCP](https://github.com/cotlet-connect/chirotouch-mcp)
- [ChiroFusion MCP](https://github.com/cotlet-connect/chirofusion-mcp)
- [Semble MCP](https://github.com/cotlet-connect/semble-mcp)
- [Nookal MCP](https://github.com/cotlet-connect/nookal-mcp)
- [Cliniko MCP](https://github.com/cotlet-connect/cliniko-mcp)
- [Gentu MCP](https://github.com/cotlet-connect/gentu-mcp)
- [splose MCP](https://github.com/cotlet-connect/splose-mcp)
- [Physitrack MCP](https://github.com/cotlet-connect/physitrack-mcp)
- [ALLDATA MCP](https://github.com/cotlet-connect/alldata-mcp)
- [Mitchell 1 ProDemand MCP](https://github.com/cotlet-connect/mitchell1-mcp)
- [Identifix MCP](https://github.com/cotlet-connect/identifix-mcp)
- [Worldpac speedDIAL MCP](https://github.com/cotlet-connect/worldpac-mcp)
- [RepairLink MCP](https://github.com/cotlet-connect/repairlink-mcp)
- [PartsTech MCP](https://github.com/cotlet-connect/partstech-mcp)
- [Fullbay MCP](https://github.com/cotlet-connect/fullbay-mcp)
- [Shopmonkey MCP](https://github.com/cotlet-connect/shopmonkey-mcp)
- [HotSchedules MCP](https://github.com/cotlet-connect/hotschedules-mcp)
- [Homebase MCP](https://github.com/cotlet-connect/homebase-mcp)
- [Sling MCP](https://github.com/cotlet-connect/sling-mcp)
- [Tanda MCP](https://github.com/cotlet-connect/tanda-mcp)
- [Rotaready MCP](https://github.com/cotlet-connect/rotaready-mcp)
- [Clover MCP](https://github.com/cotlet-connect/clover-mcp)
- [Epos Now MCP](https://github.com/cotlet-connect/eposnow-mcp)
- [SpotOn MCP](https://github.com/cotlet-connect/spoton-mcp)
- [Olo MCP](https://github.com/cotlet-connect/olo-mcp)
- [SevenRooms MCP](https://github.com/cotlet-connect/sevenrooms-mcp)
- [MaidCentral MCP](https://github.com/cotlet-connect/maidcentral-mcp)
- [Launch27 MCP](https://github.com/cotlet-connect/launch27-mcp)
- [WinTeam MCP](https://github.com/cotlet-connect/winteam-mcp)
- [CleanTelligent MCP](https://github.com/cotlet-connect/cleantelligent-mcp)
- [Clean Smarts MCP](https://github.com/cotlet-connect/cleansmarts-mcp)
- [CleanerPlanner MCP](https://github.com/cotlet-connect/cleanerplanner-mcp)
- [Squeegee MCP](https://github.com/cotlet-connect/squeegee-mcp)
- [MoeGo MCP](https://github.com/cotlet-connect/moego-mcp)
- [Gingr MCP](https://github.com/cotlet-connect/gingr-mcp)
- [PawFinity MCP](https://github.com/cotlet-connect/pawfinity-mcp)
- [Groomer.io MCP](https://github.com/cotlet-connect/groomerio-mcp)
- [PetExec MCP](https://github.com/cotlet-connect/petexec-mcp)
- [Revelation Pets MCP](https://github.com/cotlet-connect/revelationpets-mcp)
- [Kennel Connection MCP](https://github.com/cotlet-connect/kennelconnection-mcp)
- [ProPet MCP](https://github.com/cotlet-connect/propet-mcp)
- [PetLinx MCP](https://github.com/cotlet-connect/petlinx-mcp)
- [Taplink MCP](https://github.com/cotlet-connect/taplink-mcp)
- [Ko-fi MCP](https://github.com/cotlet-connect/kofi-mcp)
- [Paperbell MCP](https://github.com/cotlet-connect/paperbell-mcp)
- [CoachAccountable MCP](https://github.com/cotlet-connect/coachaccountable-mcp)
- [Kartra MCP](https://github.com/cotlet-connect/kartra-mcp)
- [WebinarJam MCP](https://github.com/cotlet-connect/webinarjam-mcp)
- [Crowdcast MCP](https://github.com/cotlet-connect/crowdcast-mcp)
- [Maven MCP](https://github.com/cotlet-connect/maven-mcp)
- [Heartbeat MCP](https://github.com/cotlet-connect/heartbeat-mcp)
- [Demio MCP](https://github.com/cotlet-connect/demio-mcp)
- [Zenfolio MCP](https://github.com/cotlet-connect/zenfolio-mcp)
- [Lightfolio MCP](https://github.com/cotlet-connect/lightfolio-mcp)
- [GotPhoto MCP](https://github.com/cotlet-connect/gotphoto-mcp)
- [Client Diary MCP](https://github.com/cotlet-connect/clientdiary-mcp)
- [ShootQ MCP](https://github.com/cotlet-connect/shootq-mcp)
- [Session MCP](https://github.com/cotlet-connect/usesession-mcp)
- [Yocale MCP](https://github.com/cotlet-connect/yocale-mcp)
- [Simple Booth MCP](https://github.com/cotlet-connect/simplebooth-mcp)
- [Floranext MCP](https://github.com/cotlet-connect/floranext-mcp)
- [DJ Intelligence MCP](https://github.com/cotlet-connect/djintelligence-mcp)
- [All apps connected through Cotlet.dev](https://github.com/cotlet-connect)

---

More: https://cotlet.dev/integrations/mcp/aisleplanner?utm_source=github&utm_medium=readme&utm_campaign=aisleplanner

Start free: https://cotlet.dev/signup?app=aisleplanner&utm_source=github&utm_medium=readme&utm_campaign=aisleplanner
