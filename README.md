# TurboTenant API integration and MCP server: connect TurboTenant to ChatGPT, Claude and any AI agent

**TurboTenant API integration and MCP server by Cotlet.dev: yes, Claude, ChatGPT and other AI agents can work in your TurboTenant account.** TurboTenant's own MCP app searches public rentals for renters; there is no official MCP server, public API or Zapier app for your landlord account (checked 26 Nov 2026). Cotlet.dev connects your own signed-in TurboTenant account to any AI agent, so you ask in plain words and the AI helps you handle rent, maintenance, leads and applications.

## What you can ask

> List open maintenance requests in TurboTenant by property and urgency, and draft a reply to each tenant. Send nothing yet.

> On the 3rd, list every lease with unpaid rent, the amount and late fees, and draft a polite reminder to each tenant.

> Show new leads on my listing from this week, sort by pre-screener answers, and draft a reply with showing times.

> Compare this week's rental applications on income, rental history and screening, and list what is missing for each.

> Export the rent roll and the tax packet for last year and put totals per property in a sheet.

## What landlords ask their AI to do in TurboTenant

From landlords' posts on Reddit, forums, review sites and the TurboTenant help center (checked 26 Nov 2026).

| Job | Ask your AI | Make it repeat |
|---|---|---|
| Triage maintenance requests | "List open maintenance requests in TurboTenant by property and urgency, and draft a reply to each tenant. Send nothing yet." | Daily |
| Who has not paid rent | "On the 3rd, list every lease with unpaid rent, the amount and late fees, and draft a polite reminder to each tenant." | Monthly |
| Answer leads and book showings | "Show new leads on my listing from this week, sort by pre-screener answers, and draft a reply with showing times." | Daily |
| Review applications side by side | "Compare this week's rental applications on income, rental history and screening, and list what is missing for each." | When applications arrive |
| Rent roll and tax packet | "Export the rent roll and the tax packet for last year and put totals per property in a sheet." | Your own endpoint, called from a sheet or n8n |
| Renewals coming up | "Which leases end in the next 60 days? Draft a renewal offer for each with the new rent after my OK." | Monthly |

Your AI asks you before it sends, books, replies or changes anything. Payments stay in your hands.

## TurboTenant API

TurboTenant has no public API, developer portal or Zapier app; reports export as CSV by hand (checked 26 Nov 2026). With Cotlet.dev you build your own TurboTenant API: show your AI agent a job once in your signed-in TurboTenant account, save it as an endpoint and call it from n8n, Make, Zapier or your own code. How it works: https://cotlet.dev/integrations/api/turbotenant

Endpoints you can build in a few minutes (none of them exists until you build it):

- `unpaid-rent`: Leases with unpaid rent, amount due and late fees
- `rent-roll`: Rent, tenant and lease dates per property
- `open-maintenance`: Requests by property, age and urgency
- `leases-ending`: Tenant, rent and end date for the period you name
- `new-leads`: Leads on your listings with pre-screener answers
- `update-request-status`: A new status on the maintenance request you name

Call one with your Cotlet API key: `POST https://cotlet.dev/api/v1/custom/unpaid-rent`. One call runs up to 90 seconds, writes wait for your OK, payments are blocked.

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

This repo is a real MCP server. It speaks MCP over stdio, lists its TurboTenant tools without any key, and forwards every tool call to the hosted Cotlet.dev server. The hosted URL above stays the recommended way. Use this when your client only starts local servers.

```json
{"mcpServers":{"turbotenant":{"command":"uvx","args":["turbotenant-mcp"],"env":{"COTLET_API_KEY":"your-key"}}}}
```

Or with Docker:

```bash
docker build -t turbotenant-mcp .
docker run -i --rm -e COTLET_API_KEY turbotenant-mcp
```

Tools: `turbotenant_guide`, `turbotenant_status`, `turbotenant_open`, `turbotenant_read`, `turbotenant_click`, `turbotenant_type`, `turbotenant_close`. Without `COTLET_API_KEY` a tool call answers: "Set COTLET_API_KEY. Get a key at https://cotlet.dev/app".

## Command line

Python 3.10+, nothing else to install. From PyPI:

```bash
pip install turbotenant-mcp        # or run it once: uvx turbotenant-mcp connect
turbotenant-mcp connect
```

Or straight from this repo:

```bash
export COTLET_API_KEY="your-key"
python3 turbotenant_agent.py connect   # ready config for Claude Code, Cursor, ChatGPT
python3 turbotenant_agent.py status    # is TurboTenant ready in your Cotlet.dev account
python3 turbotenant_agent.py guide     # TurboTenant screens and sign-in link
python3 turbotenant_agent.py read      # open TurboTenant, read the page, close the browser
python3 turbotenant_agent.py tools     # list Cotlet.dev tools
python3 turbotenant_agent.py serve     # start the stdio MCP server (same as no argument)
```

## Questions from TurboTenant users

**Does TurboTenant have an API?**

TurboTenant has no public API, developer portal or Zapier app; reports export as CSV by hand (checked 26 Nov 2026). With Cotlet.dev you build your own TurboTenant API on your signed-in account and call it from n8n, Make or your own code: https://cotlet.dev/integrations/api/turbotenant

**How do I connect TurboTenant to ChatGPT?**

Add Cotlet.dev as an app in ChatGPT (Settings → Apps, connector URL `https://cotlet.dev/mcp/v1`), sign in to TurboTenant once in your Cotlet.dev Cloud Browser, and ask ChatGPT in plain words. No code and no TurboTenant API key.

**Is there a way to use Claude with TurboTenant?**

Yes. In Claude Code run the one-line `claude mcp add` command above; in the Claude app add `https://cotlet.dev/mcp/v1` as a custom connector. Claude then works in your own TurboTenant account.

**Is there a TurboTenant MCP server?**

TurboTenant's own MCP app searches public rentals for renters. It has no official MCP server for your landlord account. Cotlet.dev is a hosted MCP server that works in your own TurboTenant account for you, with Claude, ChatGPT, Cursor, Codex, n8n, Make and Zapier.

**Can AI collect rent and chase late payments in TurboTenant?**

Your AI reads charges and payments in your signed-in TurboTenant account, lists who has not paid and the late fees, and drafts reminders. It sends them only after your OK and never moves money.

**Does TurboTenant have an API or connect to QuickBooks?**

TurboTenant has no public API and no Zapier app; data comes out as CSV exports (checked 26 Nov 2026). Your AI exports the rent roll and reports from your account and puts them in a sheet.

## Find it on

- [TurboTenant on Cotlet.dev](https://cotlet.dev/integrations/mcp/turbotenant?utm_source=github&utm_medium=readme&utm_campaign=turbotenant&utm_content=find)
- [PyPI package turbotenant-mcp](https://pypi.org/project/turbotenant-mcp/)
- [Odel](https://odel.app/modules/cotlet/turbotenant)
- [mcpbeat](https://mcpbeat.com/mcp-servers/cotlet/turbotenant/)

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
- [Innago MCP](https://github.com/cotlet-connect/innago-mcp)
- [Property Finder MCP](https://github.com/cotlet-connect/property-finder-mcp)
- [LoopNet MCP](https://github.com/cotlet-connect/loopnet-mcp)
- [Dotloop MCP](https://github.com/cotlet-connect/dotloop-mcp)
- [SkySlope MCP](https://github.com/cotlet-connect/skyslope-mcp)
- [ShowingTime MCP](https://github.com/cotlet-connect/showingtime-mcp)
- [connectMLS MCP](https://github.com/cotlet-connect/connectmls-mcp)
- [All apps connected through Cotlet.dev](https://github.com/cotlet-connect)

---

More: https://cotlet.dev/integrations/mcp/turbotenant?utm_source=github&utm_medium=readme&utm_campaign=turbotenant

Start free: https://cotlet.dev/signup?app=turbotenant&utm_source=github&utm_medium=readme&utm_campaign=turbotenant
