# Housing

Open **Guild Health > Housing** to review the guild housing information Guild Paragon has observed. This page is available to guild members once your character’s guild information has loaded.

## Scan and review

1. Start in ordinary play, outside combat.
2. Open **Housing** and choose **Scan Housing**.
3. Wait for the scan to finish before interpreting the totals.
4. Review the subdivisions and plots shown, and select the relevant owner or plot.

The scan uses the guild House Finder subdivisions available through Blizzard's APIs. It matches owner names back to the roster. Some owners can be unmatched, and an incomplete or timed-out scan does not prove a home is absent.

![Guild Health Housing map overview with subdivision dropdown and scan summary](images/permissions-member-view.png)

Use the subdivision dropdown to change maps, the mouse wheel to zoom, and drag the map background to pan while zoomed in.

## Visit a home

Hovering a plot shows its owner or occupancy and visit status. When **Click to visit** appears, clicking can start travel. Right-clicking opens the plot menu with **Visit House** or its current availability status.

![Housing plot tooltip showing visit readiness; personal names and address details redacted](images/housing-plot-tooltip.png)

Hover a plot to inspect its owner and visit status. Click to visit appears when the visit is ready.

Use the available visit action only when it is enabled and points to the home you intended. Blizzard controls whether a visit is permitted. A cached address does not guarantee that travel is currently available.

Housing is treated separately from dungeon/raid restrictions, but combat and unavailable protected data can still block actions. Wait and retry in ordinary play rather than repeatedly pressing an unavailable action.

## Roster housing icons

**Settings > General > Show housing icon in roster table** controls row icons and starts disabled. Known housing information can still appear in the selected profile. Check the selected subdivision and owner if two records look similar.

To visit from the profile, select the member, wait for the visit to prepare, then click their housing address when ready.

![Selected member's housing address and visit tooltip; personal names and address details redacted](images/housing-roster-visit.png)

Select a member to prepare their housing visit, then click the address when ready. The tooltip explains this interaction.

## When a scan looks incomplete

Run `/gp housingdebug` to see the last scan summary and unmatched owner samples. `/gp housingscan` requests another scan. Check roster data with `/gp scan` if matching is the problem.

Housing observations are local and are not a Guild Sync category. Two officers can therefore have different housing results until each scans. Include the scan summary, relevant subdivision and whether you were in a house, neighbourhood or other instance when reporting a problem.

---

[Home](Home) · [Previous: Guild Health](Guild-Health) · [Next: Upcoming Dates](Upcoming-Dates)
