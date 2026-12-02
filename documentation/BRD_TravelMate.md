**TravelMate Hotel Search and Filtering Module**

December 2026

Version 1.2

TravelMate

# Document Revisions

| **Date**   | **Version Number** | **Document Changes**                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
|------------|--------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 23.10.2026 | 1.0                | Initial version of the document                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| 26.10.2026 | 1.1                | Functional and non-functional requirements expanded: traceability to stakeholder requirements added (column "Implements SR"); requirements for filters, hotel display, recommendations, multi-currency and multi-language clarified; glossary updated                                                                                                                                                                                                                           |
| 02.12.2026 | 1.2                | SR list aligned with the agreed version (29 requirements grouped by area: search, display, filtering, sorting, additional features, history, saving, general). Reviews from external sites removed from search scope. "Rating" and "score" unified under the term "rating". Hotel request form (TM-10) removed. Introduction, business drivers and scope rewritten by priority. Functional and non-functional requirements renumbered to the new SR list and updated priorities |

## Approvals

| **Role**         | **Name** | **Title** | **Signature** | **Date** |
|------------------|----------|-----------|---------------|----------|
| Project sponsor  |          |           |               |          |
| Business owner   |          |           |               |          |
| Project manager  |          |           |               |          |
| System architect |          |           |               |          |
| Development lead |          |           |               |          |
| UX lead          |          |           |               |          |
| Quality lead     |          |           |               |          |
| Content lead     |          |           |               |          |

# Introduction

## Project Summary

The hotel search and filtering module is part of the TravelMate client application. Guests enter a destination, dates and party composition, see only hotels with available rooms, and choose an option based on price, rating, amenities and distance to the city center. The platform displays recommended hotels and marketing labels, which are generated from up-to-date availability and price data.

**Objectives**

Primary objective: increase the conversion rate from search to booking from 3% to 5% within 6 months after release by showing recommended hotels and marketing labels in search results.

Metric: share of search sessions that end in a confirmed booking. Baseline is 3%, target is 5%, deadline is 6 months after release.

Secondary objectives:

- keep search results up to date: hotels without available rooms are excluded from results, and availability and price data are refreshed within 2 seconds of a change at the hotel or in the Channel Manager;

- collect data on search queries that returned no results, to expand the hotel base in under-served segments;

- support multiple currencies and language versions to enter new markets.

**Priority Scale**

Feature priorities follow the scale defined in the Stakeholder Requirements section (1 — critical, 2 — high, 3 — medium):

- Priority 1 (critical to project success): search input, first result within 2 seconds, display of only hotels with available rooms, hotel card with total price, recommended hotels and marketing labels, price filter, sorting by price, default ordering by rating, message when no results are found, and logging of such searches;

- Priority 2 (high): filters for rating 8+, free cancellation, Wi-Fi, parking, meal options and star rating; sorting by rating and distance to the city center; map; results in batches of 20 hotels; multi-currency and multi-language; loading indicator;

- Priority 3 (medium): search history for 30 days and saved searches in the personal account.

## Background

Today, TravelMate ranks search results only by the filters and sorting the guest selects. Commercially valuable offers, including hotels with partner agreements and higher margins, get no priority in the results. The current conversion rate from search to booking is 3%.

The following problems have been identified, listed by criticality:

- Room availability is not synchronized in real time, so hotels without available rooms appear in results (priority 1);

- There is no mechanism to show recommended hotels or marketing labels, so valuable offers are not shown first (priority 1);

- There is no data on which combinations of parameters lead to no results, which makes it harder to grow the partner network (priority 1);

- The platform supports only one currency and language, which limits the audience (priority 2);

- Guests cannot return to earlier searches or save a search they are interested in (priority 3).

## Business Drivers

The feature is driven by the following business needs, listed by priority:

**Priority 1**

- Revenue growth from raising the search-to-booking conversion rate from 3% to 5%

- Higher margins from giving priority to recommended hotels

- Fulfilling obligations under partner agreements with hotels

- Fewer failed bookings and complaints caused by unavailable rooms

- Collecting data on unmet demand to develop the partner network

**Priority 2**

- Entering new markets through multi-currency and multi-language support

**Priority 3**

- Guest retention through search history and saved searches

# Project Scope

| **In scope**                                                                                                                    | **Priority** | **Out of scope**                                                                   |
|---------------------------------------------------------------------------------------------------------------------------------|--------------|------------------------------------------------------------------------------------|
| Destination input with autocomplete (city, district, landmark)                                                                  | 1            | Booking checkout and guest data entry                                              |
| Check-in and check-out date calendar with weekends highlighted                                                                  | 1            | Payment processing and refunds                                                     |
| Number of adults, children and the age of each child                                                                            | 1            | Hotel detail page (gallery, description, full data set)                            |
| Display of only hotels with available rooms; availability sync via API / Channel Manager with a delay of no more than 2 seconds | 1            | Writing, moderating and displaying guest reviews and reviews from external sites   |
| Hotel card with total price for the full stay, main room photo and distance to the city center                                  | 1            | Filters for amenities not listed in the requirements (gym, transfer, pets allowed) |
| Recommended hotels at the top of the results, based on margin and partner agreements                                            | 1            | Building our own Channel Manager (integration with existing ones via API only)     |
| Marketing labels that reflect actual data                                                                                       | 1            | Loyalty programs and promo codes                                                   |
| Nightly price slider filter and sorting by price; default ordering by rating                                                    | 1            | Chat between guest and hotel                                                       |
| Message when no results are found and logging of searches with no results                                                       | 1            |                                                                                    |
| Filters for rating 8+, free cancellation, Wi-Fi, parking, meals and star rating; filter reset                                   | 2            |                                                                                    |
| Sorting by rating and distance to the city center; one active sort at a time                                                    | 2            |                                                                                    |
| Viewing hotel location on a map                                                                                                 | 2            |                                                                                    |
| Multi-currency and multi-language support                                                                                       | 2            |                                                                                    |
| Search history for the last 30 days                                                                                             | 3            |                                                                                    |
| Saving a search in the personal account and changing dates in a saved search                                                    | 3            |                                                                                    |

## System Perspective

The hotel search and filtering module is part of the TravelMate client application and covers the user journey from entering search parameters to opening a specific hotel from the results list.

The module interacts with the following systems:

| **No.** | **Component**                              | **Purpose**                                                                                               |
|---------|--------------------------------------------|-----------------------------------------------------------------------------------------------------------|
| 1       | Hotel database                             | Hotel descriptions, amenities, photos, coordinates, rating                                                |
| 2       | Channel Manager / hotel API                | Real-time room availability and prices                                                                    |
| 3       | Maps and geolocation service               | Destination autocomplete in the selected language, hotel display on the map, distance to the city center  |
| 4       | Currency rate service                      | Conversion of prices into the selected currency                                                           |
| 5       | Recommendations module                     | Identifies recommended hotels based on margin and partner agreements                                      |
| 6       | Localization module                        | Storage of interface and reference translations (amenities, statuses, texts) and supported languages      |
| 7       | Analytics system                           | Collection of no-result search data and report generation                                                 |
| 8       | Hotel page (adjacent module, out of scope) | Passes the selected hotel and search parameters (dates, number of guests) for further viewing and booking |

## Assumptions, Constraints, Risks and Issues

<table>
<colgroup>
<col style="width: 21%" />
<col style="width: 78%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>Category</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Assumptions</td>
<td><p>Assumption 1. Hotels are connected to a Channel Manager or provide an API for sharing room availability.</p>
<p>Assumption 2. Margin and partner agreement data is available in the system and maintained up to date by the business owner.</p>
<p>Assumption 3. The permitted availability sync delay is no more than 2 seconds.</p>
<p>Assumption 4. Every hotel in the database has coordinates, rating, amenity details and photos.</p></td>
</tr>
<tr class="even">
<td>Constraints</td>
<td><p>Constraint 1. Marketing labels are shown only based on current room availability and price data (in compliance with consumer protection law).</p>
<p>Constraint 2. The solution must fit the existing platform architecture and database structure.</p>
<p>Constraint 3. Integration is possible only with Channel Managers that provide an API.</p></td>
</tr>
<tr class="odd">
<td>Risks</td>
<td><p>Risk 1. Delays or failures in hotel APIs may show unavailable rooms and lead to double bookings.</p>
<p>Risk 2. Inaccurate marketing labels may cause legal and reputational damage.</p>
<p>Risk 3. During peak load, results may take longer than 2 seconds to display.</p></td>
</tr>
<tr class="even">
<td>Issues</td>
<td><p>Issue 1. Not all hotels are connected to a Channel Manager; a way to update availability for them must be defined.</p>
<p>Issue 2. The list of supported currencies and languages for the first release is not yet defined.</p></td>
</tr>
</tbody>
</table>

# Stakeholder Requirements

<table>
<colgroup>
<col style="width: 13%" />
<col style="width: 86%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>ID</strong></th>
<th><strong>Requirement</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td colspan="2"><strong>1. Search input</strong></td>
</tr>
<tr class="even">
<td>SR-001</td>
<td><p>The guest must be able to quickly enter the main search parameters:</p>
<p>SR-001.1 — destination with autocomplete;</p>
<p>SR-001.2 — dates in a calendar with weekends highlighted; past dates unavailable;</p>
<p>SR-001.3 — number of adults and children;</p>
<p>SR-001.4 — age of each child.</p></td>
</tr>
<tr class="odd">
<td colspan="2"><strong>2. Results display</strong></td>
</tr>
<tr class="even">
<td>SR-002</td>
<td>The guest must receive search results almost instantly — first result within 2 seconds</td>
</tr>
<tr class="odd">
<td>SR-003</td>
<td>The guest must see a loading indicator while the search is running</td>
</tr>
<tr class="even">
<td>SR-004</td>
<td>The guest must see only hotels with available rooms for the selected dates; availability data must be current (delay no more than 2 seconds)</td>
</tr>
<tr class="odd">
<td>SR-005</td>
<td>The guest must see 20 hotels per page and the total number of hotels found</td>
</tr>
<tr class="even">
<td>SR-006</td>
<td>The default order of results is by rating</td>
</tr>
<tr class="odd">
<td>SR-007</td>
<td>The guest must see on the hotel card the total price for the full stay, the main room photo and the distance to the city center</td>
</tr>
<tr class="even">
<td>SR-008</td>
<td>The guest must be able to go from the hotel card on the results page to the hotel page in one click</td>
</tr>
<tr class="odd">
<td>SR-009</td>
<td>The system must show recommended hotels (based on margin and partner agreements) at the top of the results list, provided they match the guest's search parameters and filters</td>
</tr>
<tr class="even">
<td>SR-010</td>
<td>The system must show precise marketing labels on hotel cards (for example, "Only 1 room left", "Best price")</td>
</tr>
<tr class="odd">
<td colspan="2"><strong>3. Filtering</strong></td>
</tr>
<tr class="even">
<td>SR-011</td>
<td>The guest must be able to filter results by nightly price using a slider</td>
</tr>
<tr class="odd">
<td>SR-012</td>
<td>The guest must be able to filter results by rating 8+</td>
</tr>
<tr class="even">
<td>SR-013</td>
<td>The guest must be able to filter results to hotels with free cancellation</td>
</tr>
<tr class="odd">
<td>SR-014</td>
<td>The guest must be able to filter results to hotels with Wi-Fi</td>
</tr>
<tr class="even">
<td>SR-015</td>
<td>The guest must be able to filter results to hotels with parking</td>
</tr>
<tr class="odd">
<td>SR-016</td>
<td>The guest must be able to filter results by meal options (including breakfast)</td>
</tr>
<tr class="even">
<td>SR-017</td>
<td>The guest must be able to filter results by star rating</td>
</tr>
<tr class="odd">
<td>SR-018</td>
<td>The guest must be able to apply several filters at the same time</td>
</tr>
<tr class="even">
<td colspan="2"><strong>4. Sorting</strong></td>
</tr>
<tr class="odd">
<td>SR-019</td>
<td>The guest must be able to sort results by price</td>
</tr>
<tr class="even">
<td>SR-020</td>
<td>The guest must be able to sort results by rating</td>
</tr>
<tr class="odd">
<td>SR-021</td>
<td>The guest must be able to sort results by distance from the city center</td>
</tr>
<tr class="even">
<td>SR-022</td>
<td>When filters change, sorting must reset to the default value</td>
</tr>
<tr class="odd">
<td>SR-023</td>
<td>Only one sort option can be active at a time</td>
</tr>
<tr class="even">
<td colspan="2"><strong>5. Additional features</strong></td>
</tr>
<tr class="odd">
<td>SR-024</td>
<td>The guest must be able to see a hotel's location on a map: via a button on the hotel card on the results page and on the hotel page</td>
</tr>
<tr class="even">
<td colspan="2"><strong>6. Search history</strong></td>
</tr>
<tr class="odd">
<td>SR-025</td>
<td>The guest must be able to see their search history for the last 30 days</td>
</tr>
<tr class="even">
<td colspan="2"><strong>7. Saved searches</strong></td>
</tr>
<tr class="odd">
<td>SR-026</td>
<td>The guest must be able to save a search in the personal account</td>
</tr>
<tr class="even">
<td>SR-027</td>
<td>The guest must be able to change dates in a saved search</td>
</tr>
<tr class="odd">
<td colspan="2"><strong>8. General requirements</strong></td>
</tr>
<tr class="even">
<td>SR-028</td>
<td>The system must collect data on searches for which users found no results</td>
</tr>
<tr class="odd">
<td>SR-029</td>
<td>The system must support multiple currencies and languages</td>
</tr>
</tbody>
</table>

Requirement priorities are set out in the functional requirements in the Functional Requirements section on a scale of 1 to 5: 1 — critical, 2 — high, 3 — medium, 4 — low, 5 — future.

# Functional Requirements

Each functional requirement implements one or more stakeholder requirements (see Stakeholder Requirements); the link is shown in the "Implements SR" column.

| **Req. ID**                   | **Priority** | **Description**                                                                                                                                                                                            | **Rationale**                                                                                                                                  | **Implements SR**  | **Affected Stakeholders**             |
|-------------------------------|--------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------|--------------------|---------------------------------------|
| **Search Input**              |              |                                                                                                                                                                                                            |                                                                                                                                                |                    |                                       |
| FR-G-001                      | 1            | After 2 characters are entered in the destination field, the system shows suggestions grouped by type: city, district, landmark. If there are no matches, "Destination not found" is shown                 | Users expect a smart input field; autocomplete speeds up entry and prevents misspelled destinations                                            | SR-001.1           | Guest                                 |
| FR-G-002                      | 1            | Check-in and check-out date calendar with weekends (Saturday and Sunday) highlighted. Past dates are unavailable; the check-out date must be after the check-in date                                       | Weekend prices usually differ from weekday prices; highlighting helps guests plan the trip                                                     | SR-001.2           | Guest                                 |
| FR-G-003                      | 1            | Party composition: adults are required, minimum 1; children are optional (0 or more); the age of each child (0–17) is selected separately. A child is a guest who has not turned 18 by the check-out date  | Children's ages affect the price; the guest should see the correct price already at the search stage                                           | SR-001.3, SR-001.4 | Guest                                 |
| FR-G-004                      | 1            | The "Search" button is disabled and empty fields are highlighted until the destination, dates, number of adults and the age of each child (if any) are provided                                            | Prevents showing incorrect prices and availability, which depend on party composition and children's ages                                      | SR-001             | Guest                                 |
| **Results Display**           |              |                                                                                                                                                                                                            |                                                                                                                                                |                    |                                       |
| FR-G-005                      | 2            | From the moment "Search" is clicked until results appear, the message "Your request is being processed, please wait" and a loading indicator are shown                                                     | Gives the guest feedback while waiting and reduces abandonment                                                                                 | SR-002, SR-003     | Guest                                 |
| FR-G-006                      | 1            | The first search result is displayed no later than 2 seconds after "Search" is clicked; further results are loaded in batches                                                                              | The guest sees the first options immediately, even when there are many results                                                                 | SR-002             | Guest                                 |
| FR-G-007                      | 1            | Results include only hotels with available rooms for the selected dates; availability data is refreshed with a delay of no more than 2 seconds                                                             | Prevents showing unavailable rooms and the failed bookings and complaints that follow                                                          | SR-004             | Guest, Business Owner                 |
| FR-G-008                      | 2            | Results are shown in batches of 20 hotels; the total number of hotels found is shown above the list; the next batch loads on scroll                                                                        | Fast display of the first results regardless of the total number of hotels                                                                     | SR-005             | Guest                                 |
| FR-G-009                      | 1            | The default order of results is by rating, highest first                                                                                                                                                   | A clear default sort for most guests                                                                                                           | SR-006             | Guest                                 |
| FR-G-010                      | 1            | The hotel card shows the total price for the full stay, the main room photo and the distance to the city center                                                                                            | Guests compare options in the list without opening each hotel                                                                                  | SR-007             | Guest                                 |
| FR-G-011                      | 2            | Clicking a hotel card on the results page opens the hotel page with one click                                                                                                                              | Fewer steps to reach the hotel page                                                                                                            | SR-008             | Guest                                 |
| FR-G-012                      | 1            | Recommended hotels appear at the top of the list and are marked with the label "Recommended by TravelMate"; the label stays in place for any sort order                                                    | Offers that benefit the platform receive display priority                                                                                      | SR-009             | Business Owner, Guest, Partner Hotels |
| FR-G-013                      | 1            | Marketing labels ("Only 1 room left", "Best price") are generated from current availability and price data and are shown only while that data is current                                                   | Labels must be accurate; otherwise they create legal and reputational risks                                                                    | SR-010             | Guest, Business Owner                 |
| **Filtering**                 |              |                                                                                                                                                                                                            |                                                                                                                                                |                    |                                       |
| FR-G-014                      | 1            | Nightly price filter as a slider with minimum and maximum values                                                                                                                                           | Budget is one of the main criteria for choosing a hotel                                                                                        | SR-011             | Guest                                 |
| FR-G-015                      | 2            | Rating 8+ filter: only hotels rated 8 or higher are shown                                                                                                                                                  | Removes hotels with low scores                                                                                                                 | SR-012             | Guest                                 |
| FR-G-016                      | 2            | Free cancellation filter: only hotels with free cancellation are shown                                                                                                                                     | Reduces the financial risk of changing plans                                                                                                   | SR-013             | Guest                                 |
| FR-G-017                      | 2            | Wi-Fi filter: only hotels with Wi-Fi are shown                                                                                                                                                             | A basic criterion for many guests                                                                                                              | SR-014             | Guest                                 |
| FR-G-018                      | 2            | Parking filter: only hotels with parking are shown                                                                                                                                                         | Important for guests arriving by car                                                                                                           | SR-015             | Guest                                 |
| FR-G-019                      | 2            | Meal filter: hotels with the selected meal option, including breakfast, are shown                                                                                                                          | Meal plans are a common factor when comparing prices                                                                                           | SR-016             | Guest                                 |
| FR-G-020                      | 2            | Star rating filter: one or more values can be selected                                                                                                                                                     | A familiar measure of hotel class                                                                                                              | SR-017             | Guest                                 |
| FR-G-021                      | 2            | Filters work together with AND logic: only hotels that match the search parameters and all selected filters are shown. The "Reset filters" button returns all filters to their initial state               | Guests combine several criteria and can quickly return to the full list                                                                        | SR-018             | Guest                                 |
| FR-G-022                      | 1            | If no hotels match the selected parameters and filters, "No hotels match the selected parameters" is shown with a suggestion to reset filters; the event is logged                                         | Keeps the guest on the platform instead of an empty screen; records the no-results scenario                                                    | SR-018, SR-028     | Guest, Business Owner                 |
| **Sorting**                   |              |                                                                                                                                                                                                            |                                                                                                                                                |                    |                                       |
| FR-G-023                      | 1            | Sorting by price (ascending and descending)                                                                                                                                                                | One of the main ways to compare options                                                                                                        | SR-019             | Guest                                 |
| FR-G-024                      | 2            | Sorting by rating (ascending and descending)                                                                                                                                                               | An alternative way to choose by quality                                                                                                        | SR-020             | Guest                                 |
| FR-G-025                      | 2            | Sorting by distance to the city center                                                                                                                                                                     | Important for guests who need to stay close to the center                                                                                      | SR-021             | Guest                                 |
| FR-G-026                      | 2            | When any filter changes, sorting returns to the default value                                                                                                                                              | Sorting must not persist silently after the criteria change                                                                                    | SR-022             | Guest                                 |
| FR-G-027                      | 2            | Only one sort is active at a time; selecting a new sort replaces the previous one                                                                                                                          | Avoids ambiguous result order                                                                                                                  | SR-023             | Guest                                 |
| **Additional Features**       |              |                                                                                                                                                                                                            |                                                                                                                                                |                    |                                       |
| FR-G-028                      | 2            | The "Show on map" button appears on the hotel card on the results page and on the hotel page. If the map service is unavailable, the button is hidden                                                      | Guests see where the hotel is relative to the places they care about                                                                           | SR-024             | Guest                                 |
| **Search History and Saving** |              |                                                                                                                                                                                                            |                                                                                                                                                |                    |                                       |
| FR-G-029                      | 3            | The system stores the guest's search history for the last 30 days                                                                                                                                          | Guests quickly return to earlier searches                                                                                                      | SR-025             | Guest                                 |
| FR-G-030                      | 3            | The guest can save a search in the personal account                                                                                                                                                        | Retention: the guest returns to a search they care about                                                                                       | SR-026             | Guest                                 |
| FR-G-031                      | 3            | The guest can change dates in a saved search and get updated results                                                                                                                                       | A saved search can be reused for other dates without re-entering all parameters                                                                | SR-027             | Guest                                 |
| **General Requirements**      |              |                                                                                                                                                                                                            |                                                                                                                                                |                    |                                       |
| FR-G-032                      | 2            | The guest selects the display currency for prices and the interface language; the list of currencies and languages for the first release is to be confirmed                                                | Entry into new markets through multi-currency and multi-language support                                                                       | SR-029             | Guest, Business Owner                 |
| **Security Requirements**     |              |                                                                                                                                                                                                            |                                                                                                                                                |                    |                                       |
| FR-S-002                      | 1            | Margin data and the terms of partnership agreements must not be sent to the front end or displayed to the guest                                                                                            | Commercial terms are confidential information of the platform and its partners                                                                 | SR-009             | Business Owner, Partner Hotels        |
| **Reporting Requirements**    |              |                                                                                                                                                                                                            |                                                                                                                                                |                    |                                       |
| FR-R-001                      | 1            | The system must log searches with no results: destination, dates, number of adults and children, children's ages, applied filters, currency, language, date and time of the query                          | Business owner requirement: data on unmet demand is needed to expand the hotel base in under-served segments                                   | SR-028             | Business Owner                        |
| FR-R-002                      | 1            | The system must log cases where the number of results dropped to zero after a filter was applied, indicating the filter that caused it                                                                     | The business owner wants to know which filters users select but find no results for                                                            | SR-028             | Business Owner                        |
| FR-R-003                      | 2            | The system must generate a report on searches with no results broken down by destination, period, price range and filters, with export to Excel / CSV                                                      | Enables decisions on onboarding new hotels based on the collected data                                                                         | SR-028             | Business Owner                        |
| FR-R-004                      | 3            | The system must generate a search-to-booking conversion report broken down by: recommended / other hotels, hotels with / without marketing tags                                                            | Allows assessing the contribution of recommendations and tags to conversion growth from 3% to 5%                                               | SR-009, SR-010     | Business Owner                        |
| **Usability Requirements**    |              |                                                                                                                                                                                                            |                                                                                                                                                |                    |                                       |
| FR-U-001                      | 2            | On mobile devices, filters open in a separate panel; selected filters are marked with checkboxes, and the number of selected filters is displayed on the button that opens the panel (e.g., "Filters (2)") | Users often search for hotels "on the go"; on a small screen, filters do not cover the results, and the guest sees how many filters are active | SR-011–SR-018      | Guest                                 |

# Non-Functional Requirements

Non-functional requirements define quality characteristics of the solution (speed, data freshness, reliability, usability) and are linked to stakeholder requirements.

| **ID**  | **Requirement**                                                                                                                                                                                                                           | **Implements SR**              |
|---------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------|
| NFR-001 | Time from clicking "Search" to displaying the first result is no more than 2 seconds for 95% of requests under normal load                                                                                                                | SR-002                         |
| NFR-002 | Time to refresh results after applying filters or sorting is no more than 1 second for 95% of requests                                                                                                                                    | SR-011–SR-023                  |
| NFR-003 | Autocomplete suggestions appear no more than 300 ms after a character is entered                                                                                                                                                          | SR-001                         |
| NFR-004 | Calculation of recommended hotels and marketing labels is completed within the time set in NFR-001 and does not increase results display time                                                                                             | SR-002, SR-009, SR-010         |
| NFR-005 | NFR-001 and NFR-002 are maintained at a load 3 times the average normal load (peak load to be confirmed with the business owner)                                                                                                          | SR-002                         |
| NFR-006 | Changes in room availability and prices in the Channel Manager / hotel API are reflected in search results no later than 2 seconds after the change                                                                                       | SR-004, SR-010                 |
| NFR-007 | Marketing labels are generated from availability and price data received no more than 2 seconds before display; if the data is older, the label is not shown                                                                              | SR-010                         |
| NFR-008 | Re-checking room availability when a guest opens a hotel page takes no more than 1 second                                                                                                                                                 | SR-008                         |
| NFR-009 | Currency rates are updated at least once a day                                                                                                                                                                                            | SR-029                         |
| NFR-010 | Availability of the search module is at least 99.5% per month                                                                                                                                                                             | SR-002, SR-004                 |
| NFR-011 | A failure of an external service does not stop search: if the map service is unavailable, the results list keeps working and the "Show on map" button is hidden; if the currency service is unavailable, the last received rates are used | SR-024, SR-029                 |
| NFR-012 | New currencies and languages are added through settings and reference data without code changes                                                                                                                                           | SR-029                         |
| NFR-013 | The search and results interface is responsive and displays correctly on screens 320 px wide and up (smartphones, tablets, desktops); all search, filter and map functions are available on mobile devices                                | SR-001, SR-002, SR-018, SR-024 |
| NFR-014 | The touch target size for controls on mobile devices is at least 44×44 px                                                                                                                                                                 | SR-001, SR-005, SR-011, SR-024 |
| NFR-015 | The module supports the two latest versions of Chrome, Safari, Firefox and Edge, as well as Safari on iOS and Chrome on Android                                                                                                           | SR-001, SR-002, SR-024         |
| NFR-016 | Data exchange between the client, the search module and external systems uses the secure HTTPS protocol (TLS 1.2 or higher)                                                                                                               | SR-004, SR-010                 |
| NFR-017 | Logs of searches with no results, the change log for recommendation settings and the log of marketing label impressions are retained for at least 12 months                                                                               | SR-028, SR-009, SR-010         |

# List of Acronyms

| **Abbreviation** | **Full form**                                                                                 |
|------------------|-----------------------------------------------------------------------------------------------|
| BRD              | Business Requirements Document                                                                |
| API              | Application Programming Interface — a programming interface for data exchange between systems |
| SR               | Stakeholder Requirement                                                                       |
| FR               | Functional Requirement                                                                        |
| NFR              | Non-Functional Requirement                                                                    |

# Glossary of Terms

| **Term**                          | **Definition**                                                                                                                                                                                                                                                                                                 |
|-----------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Search-to-booking conversion      | Share of search sessions that end in a confirmed booking                                                                                                                                                                                                                                                       |
| Channel Manager                   | A system that synchronizes a hotel's room availability and prices across booking platforms                                                                                                                                                                                                                     |
| Rating                            | Hotel score based on guest reviews; the single term used in the interface and documentation                                                                                                                                                                                                                    |
| Recommended hotels                | Hotels selected by the recommendations module based on margin and partner agreements that match the guest's search parameters and filters and have rooms available for the selected dates. They are marked with the "Recommended by TravelMate" label and appear at the top of the list under the default sort |
| "Recommended by TravelMate" label | A green label on a recommended hotel's card that stays in place for any sort order                                                                                                                                                                                                                             |
| Marketing label                   | A label on a hotel card (for example, "Only 1 room left", "Best price") generated from current room availability and price data                                                                                                                                                                                |
| Results batch                     | A group of 20 hotels shown in the results list, extended on scroll                                                                                                                                                                                                                                             |
| Hotel card                        | An item in the results list showing the total price for the full stay, the main room photo, distance to the city center and marketing labels                                                                                                                                                                   |
| Child                             | A guest who has not turned 18 by the check-out date                                                                                                                                                                                                                                                            |
