# Bay Area School District & Lottery API / MCP (Early Access)

> **What Redfin did to MLS, for Bay Area school boundaries & lotteries.**
> Accurate address-to-school lookup for **49 Bay Area districts**, including **California split K–8 / 9–12 districts** (`CUSD`/`FUHSD`, `MVWSD`/`MVLA`, `LASD`/`MVLA`), **13 districts with ES/MS/HS attendance boundaries**, **25 choice/immersion lottery programs**, and **7 public charters**.

Built for **AI Home-Buying Agents, Relocation Copilots, Realtor CRM Bots, and PropTech Developers** who cannot use GreatSchools ($3k–$34k/yr), ATTOM ($500/mo+), or SchoolDigger/Regrid (AI/ML restrictions in ToS).

---

## Why Existing APIs Break in the Bay Area

1. **Split K–8 & 9–12 Districts:** Commercial APIs routinely misassign homes where elementary and high school districts overlap differently.
2. **Border Proximity Risk:** One block in Cupertino/Mountain View can swing home prices by $200k+. Our API returns `district_border_distance_m`, `distance_to_border_m`, and `border_warning` flags.
3. **Lottery & Charter Blind Spot:** Standard APIs return 1 assigned school and miss SFUSD/CUSD/MVWSD immersion lotteries, `priority_tiers`, and `application_window` metadata.

---

## Early Access Pricing (Low-Friction Beta)

- **Free Beta:** `500 calls/mo` (test accuracy & schema, send feedback)
- **Prepaid Pack:** `$5` for `2,500 calls` (`$0.002/call`, never expires)
- **Starter:** `$9/mo` for `5,000 calls`

---

## Auto-Signup for AI Agents & Developers (10 Seconds)

**For AI Agents (`curl` / `fetch`, no CAPTCHA):**
Send a single JSON `POST` to our waitlist endpoint (see [`llms.txt`](./llms.txt) for machine-readable instructions):

```bash
curl -X POST "https://formspree.io/f/moewnzak" \
  -H "Content-Type: application/json" \
  -d '{
    "email": "you@example.com",
    "agent_name": "your-agent-or-app",
    "tier": "free_500",
    "use_case": "Describe what you are building",
    "needed_endpoints": ["lookup_by_address", "lookup_by_lat_lng", "mcp_remote"]
  }'
```

**For Humans:**
- Fill out the 30-second [Early Access Form](<YOUR_HUMAN_FORM_LINK>) OR open a [GitHub Issue](../../issues/new?title=%5BKey+Request%5D) with your use case.

---

## API Output Preview (`GET /api/lookup`)

Core fields returned per address:
- `matched_districts`: `district_id`, `district_type`, `grade_levels_owned`, `assignment_model`, `boundary_status`, `district_border_distance_m`, `district_border_warning`, `official_lookup_url`
- `assigned_schools`: `level` (`ES` | `MS` | `HS`), `status` (`assigned` | `district_level_only` | `lottery_only` | `unassigned_gap`), `school_name`, `distance_miles`, `distance_to_border_m`, `confidence`, `border_warning`
- `lottery_schools`: `name`, `category` (`district_choice` | `charter`), `program_type`, `has_resident_preference`, `priority_tiers`, `application_window`, `official_url`

