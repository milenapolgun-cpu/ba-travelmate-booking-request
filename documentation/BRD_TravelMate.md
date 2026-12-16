# TravelMate

**Hotel search and filtering module**

Business Requirements Document (BRD) · Version 1.5 · December 2026

## Change history

| **Date** | **Version number** | **Document changes** |
|---|---|---|
| 23.10.2026 | 1.0 | Initial version of the document |
| 26.10.2026 | 1.1 | Functional and non-functional requirements have been refined: traceability to stakeholder requirements has been added (column "Implements SR"); requirements for filters, display of hotels, recommendations, multi-currency and multi-language support have been clarified; the glossary has been updated |
| 02.12.2026 | 1.2 | SR list aligned with the agreed version (29 requirements grouped by area: search, display, filtering, sorting, additional features, history, saving, general). Reviews from external sites removed from search scope. "Rating" and "score" unified under the term "rating". Hotel request form (TM-10) removed. Introduction, business drivers and scope rewritten by priority. Functional and non-functional requirements renumbered to the new SR list and updated priorities |
| 15.12.2026 | 1.3 | Requirements aligned: SLA, availability, sorting, search history and saving. Priority scale aligned with SR-002: the first 20 hotel cards and the total number of hotels found within 2 seconds. The rule on updating availability within 2 seconds removed from the goals and assumptions (see FR-G-007, NFR-006). FR-G-007: behaviour added for when rooms run out before the hotel page is opened |
| 16.12.2026 | 1.4 | Phased delivery in three sprints and the MVP scope added. Requirements and priorities unchanged |
| 16.12.2026 | 1.5 | Stakeholder requirements merged: SR-019 now also covers SR-020, SR-021 and SR-023; SR-027 also covers SR-030, SR-031 and SR-032. 26 requirements instead of 32. Functionality and priorities unchanged |

### Approval

| **Role** | **Full name** | **Position** | **Signature** | **Date** |
|---|---|---|---|---|
| Project sponsor | | | | |
| Business owner | | | | |
| Project manager | | | | |
| System architect | | | | |
| Development lead | | | | |
| UX lead | | | | |
| Quality lead | | | | |
| Content lead | | | | |

## Introduction

### Project summary

The hotel search and filtering module is part of the TravelMate client side. The guest sets the destination, dates and number of guests, sees only hotels with available rooms, and chooses an option taking into account price, rating, amenities and distance to the centre. The platform displays recommended hotels and marketing tags, which are formed on the basis of current data on availability and price.

#### Goals

Main goal: increase the conversion from search to booking from 3% to 5% within 6 months after release by showing recommended hotels and marketing tags in the search results.

Metric: share of search sessions that end with a confirmed booking. Baseline value — 3%, target — 5%, term — 6 months after release.

Additional goals:

- ensure the relevance of search results: hotels without free rooms are excluded from the results, and availability and price data are requested at the time of the search and checked again when the hotel page is opened;
- collect data on search queries for which guests did not find results, in order to expand the hotel base in under-supplied segments;
- support several currencies and language versions to enter new markets.

#### Priority scale

Feature priorities are taken from the scale of the "Stakeholder requirements" section (1 — critical, 2 — high, 3 — medium):

- priority 1 (critical for project success): entering search parameters, displaying the first 20 hotel cards and the total number of hotels found within 2 seconds, showing only hotels with available rooms, a hotel card with the total price, recommended hotels and marketing tags, price filter, sorting by price, default sorting by rating, a message when there are no results and logging of such searches;
- priority 2 (high): filters by rating 8+, free cancellation, Wi-Fi, parking, meals and star rating; sorting by rating and distance to the centre; map; batches of 20 hotels; multi-currency and multi-language support; loading indicator;
- priority 3 (medium): search history for 30 days and saving a search in the personal account.

The functions are delivered in phases over three sprints. The MVP is released after sprint 1: entering search parameters, a list of hotels with available rooms and the total price, ordered by rating, recommended hotels, the price filter and going to the hotel page. The other functions, including some priority 1 functions, are added in sprints 2 and 3. The requirements for these functions apply once they are delivered; until then, search results are displayed within 5 seconds.

### Background

At present, the TravelMate system forms search results only on the basis of the filters and sorting selected by the guest. Commercially favourable offers, including hotels with partner agreements and higher margins, do not receive priority in the results. The current conversion from search to booking is 3%.

Taking priorities into account, the following problems have been identified, listed by degree of criticality:

- data on room availability is not synchronised in real time, so hotels without free rooms are displayed in the results (priority 1);
- there is no mechanism for showing recommended hotels and marketing tags, so favourable offers are not shown first (priority 1);
- there is no data on which combinations of parameters users do not find results for, which makes it difficult to develop the partner network (priority 1);
- the platform does not support several currencies and languages, which limits the audience (priority 2);
- the guest cannot return to previous searches and save the option of interest (priority 3).

### Business drivers

The development of the function is driven by the following business needs, listed by priority:

#### Priority 1

- Revenue growth through an increase in the conversion from search to booking from 3% to 5%
- Higher margin on sales through priority display of recommended hotels
- Fulfilment of obligations under partner agreements with hotels
- Reduction in the number of refusals and complaints related to booking unavailable rooms
- Obtaining data on unmet demand for developing the partner network

#### Priority 2

- Entering new markets through multi-currency and multi-language support

#### Priority 3

- Retaining guests through search history and saving a search

## Project scope

| **In scope** | **Priority** | **Out of scope** |
|---|---|---|
| Entering a destination with autocomplete (city, district, attraction) | 1 | Booking checkout and entering guest data |
| Calendar of check-in and check-out dates with weekends highlighted | 1 | Processing payments and refunds |
| Specifying the number of adults, children and the age of each child | 1 | Detailed hotel page (gallery, description, full set of data) |
| Showing only hotels with available rooms; synchronisation of availability via API / Channel Manager; availability is checked during the search and when the hotel page is opened | 1 | Writing, moderation and display of guest reviews and reviews from external websites |
| Hotel card with the total price for the whole period, a photo of the main room and the distance to the centre | 1 | Filters for amenities not listed in the requirements (gym, transfer, pets allowed) |
| Recommended hotels at the top of the list based on margin and partner agreements | 1 | Development of an own Channel Manager (only integration with existing ones via API) |
| Marketing tags that correspond to reality, based on current data | 1 | Loyalty programmes and promo codes |
| Filter by price per night (slider) and sorting by price; default sorting by rating | 1 | Chat between the guest and the hotel |
| A message when there are no results and logging of searches without results | 1 | |
| Filters by rating 8+, free cancellation, Wi-Fi, parking, meals and star rating; resetting filters | 2 | |
| Sorting by rating and distance to the centre; one active sorting | 2 | |
| Viewing the hotel's location on the map | 2 | |
| Multi-currency and multi-language support | 2 | |
| Search history for the last 30 days | 3 | |
| Saving a search in the personal account and changing dates in a saved search | 3 | |

### System context

The hotel search and filtering module is part of the TravelMate platform's client side and covers the user path from entering search parameters to moving to a specific hotel from the results list.

The module interacts with the following systems:

| **No.** | **Component** | **Purpose** |
|---|---|---|
| 1 | Hotel database | Hotel descriptions, amenities, photos, coordinates, rating |
| 2 | Channel Manager / hotel API | Current availability of rooms and prices in real time |
| 3 | Map and geolocation service | Destination autocomplete in the interface language, display of the hotel on the map, distance to the centre |
| 4 | NBU rate (official rate for the day of the search) | Conversion of prices into the selected currency |
| 5 | Recommendations module | Determination of recommended hotels based on margin and partner agreements |
| 6 | Localisation module | Translations of interface elements and reference data (amenities, statuses, texts), language support |
| 7 | Analytics system | Collection of data on searches without results and generation of reports |
| 8 | Hotel page (adjacent module, outside the project scope) | Transfer of the selected hotel and search parameters (dates, number of guests) for further viewing and booking |

### Assumptions, constraints, risks and issues

| **Category** | **Description** |
|---|---|
| Assumptions | Assumption 1. Hotels are connected to a Channel Manager or provide an API for transferring room availability data.<br>Assumption 2. Data on margins and partner agreements is available in the system and is kept up to date by the business owner.<br>Assumption 3. For each hotel in the database, coordinates, rating, information on amenities and photos are filled in. |
| Constraints | Constraint 1. Marketing tags are displayed only on the basis of current data on room availability and price (in compliance with consumer protection legislation).<br>Constraint 2. The solution must comply with the existing architecture and database structure of the platform.<br>Constraint 3. Integration is possible only with Channel Managers that provide an API. |
| Risks | Risk 1. Delays or failures of hotel APIs may lead to the display of unavailable rooms and double bookings.<br>Risk 2. Inaccurate marketing tags may lead to legal and reputational consequences.<br>Risk 3. During peak load periods, the time to display results may exceed 2 seconds. |
| Issues | Problem 1. Not all hotels are connected to a Channel Manager. For such hotels availability is not confirmed: they are shown with the mark "Availability to be confirmed". |

## Stakeholder requirements

| **ID** | **Requirement** |
|---|---|
| **Entering search parameters** | |
| SR-001 | The guest must quickly specify the main search parameters:<br>SR-001.1 — destination with autocomplete;<br>SR-001.2 — dates in the calendar with weekends highlighted; past dates are unavailable;<br>SR-001.3 — number of adults and children;<br>SR-001.4 — age of each child. |
| **Displaying results** | |
| SR-002 | The guest must receive search results almost instantly — the first 20 hotel cards and the total number of hotels found within 2 seconds |
| SR-003 | The guest must see a loading indicator while the search is running |
| SR-004 | The guest must see hotels with available rooms for the selected dates; hotels without a Channel Manager connection are shown with the mark "Availability to be confirmed"; availability data is current at the time of the search and is checked again when the hotel page is opened |
| SR-005 | The guest must see 20 hotels per page and the total number of hotels found |
| SR-006 | The default order of results is by rating |
| SR-007 | The guest must see on the hotel card the total price for the whole period, a photo of the main room and the distance to the centre |
| SR-008 | The guest must go from the hotel card on the search results page to the hotel page in one click |
| SR-009 | The system must place recommended hotels (based on margin and partner agreements) that match the guest's search parameters and filters at the top of the list |
| SR-010 | The system must display accurate marketing tags on hotel cards (for example, "Only 1 room left", "Best price") |
| **Filtering** | |
| SR-011 | The guest must filter the results by price per night using a slider |
| SR-012 | The guest must filter the results by rating 8+ |
| SR-013 | The guest must filter the results by the availability of free cancellation |
| SR-014 | The guest must filter the results by the availability of Wi-Fi |
| SR-015 | The guest must filter the results by the availability of parking |
| SR-016 | The guest must filter the results by type of meals (including breakfast) |
| SR-017 | The guest must filter the results by the number of stars |
| SR-018 | The guest must apply several filters at the same time |
| **Sorting** | |
| SR-019 | The guest must sort the results by price, rating or distance from the city centre; only one sorting may be active at the same time |
| SR-022 | When filters change, the selected sorting must be kept |
| **Additional features** | |
| SR-024 | The guest must see the hotel's location on the map: via a button on the hotel card on the search results page and on the hotel page |
| **Search history** | |
| SR-025 | The guest must see the history of their searches for the last 30 days |
| **Saving a search** | |
| SR-026 | The guest must save a search in the personal account |
| SR-027 | The guest must manage a saved search: change the dates, rename it, see hotels that do not match its conditions for the new dates in grey, with the reason indicated, and save no more than 20 searches in the "Saved search" folder |
| **General requirements** | |
| SR-028 | The system must collect data on searches for which users did not find results |
| SR-029 | The system must support several currencies and languages |

The priorities of requirements are given in the functional requirements (section "Functional requirements") on the scale: 1 — critical, 2 — high, 3 — medium, 4 — low, 5 — for the future.

## Functional requirements

Each functional requirement implements one or more stakeholder requirements (section "Stakeholder requirements"); the link is indicated in the column "Implements SR".

| **Requirement No.** | **Priority** | **Description** | **Rationale** | **Implements SR** | **Stakeholders** |
|---|---|---|---|---|---|
| **Entering search parameters** | | | | | |
| FR-G-001 | 1 | After 2 characters are entered in the destination field, the system shows hints grouped by type: city, district, attraction. If there are no matches — "Destination not found" | Users expect a "smart" input field; autocomplete speeds up entry and eliminates errors in names | SR-001.1 | Guest |
| FR-G-002 | 1 | Calendar of check-in and check-out dates with weekends (Sat and Sun) highlighted. Dates in the past are unavailable (according to the hotel's time zone); the check-out date must be later than the check-in date | The cost at weekends usually differs from weekdays; highlighting helps to plan the trip | SR-001.2 | Guest |
| FR-G-003 | 1 | Composition of guests: adults — a mandatory field, from 1 to 10; children — an optional field, from 0 to 10; the age of each child (0–17 years) is selected separately. A child is a guest who has not yet turned 18 on the check-out date; the age is given in full years on the check-out date, the date of birth is not requested | The age of children affects the price; the guest must see the correct cost already at the search stage | SR-001.3, SR-001.4 | Guest |
| FR-G-004 | 1 | The "Search" button is blocked, unfilled fields are highlighted until the destination, dates, number of adults and the age of each child (if there are children) are specified | Excludes the display of an incorrect price and availability, which depend on the composition of guests and the age of children | SR-001 | Guest |
| **Displaying results** | | | | | |
| FR-G-005 | 2 | If the results are not ready 2 seconds after "Search" is pressed, the message "Please wait, your request is being processed" and a loading indicator are displayed. If the results are not ready after 10 seconds or the server returns an error, the indicator disappears and the message "An error occurred, please try again" and the "Retry" button are shown | Gives the guest feedback while waiting and reduces the number of refusals | SR-002, SR-003 | Guest |
| FR-G-006 | 1 | The first 20 hotel cards and the total number of hotels found are displayed at the same time, as one batch, no later than 2 seconds after "Search" is pressed; the next batches open with the "Show more" button | The guest immediately sees the results, even if there are many hotels | SR-002 | Guest |
| FR-G-007 | 1 | In the results — hotels with available rooms for the selected dates; hotels without a Channel Manager connection are shown with the mark "Availability to be confirmed"; availability data is requested at the time of the search; a repeated check is performed when the hotel page is opened. If the repeated check shows that no rooms are left, the message "No rooms left for the selected dates" is shown and the guest stays on the search results page | Excludes the display of unavailable rooms and the refusals and complaints associated with them | SR-004 | Guest, Business owner |
| FR-G-008 | 2 | Results are displayed in batches of 20 hotels; at the bottom of the page, next to the "Show more" button, is the total number of hotels found; the next batch opens with the "Show more" button at the bottom of the page | Fast display of the first results regardless of the total number of hotels | SR-005 | Guest |
| FR-G-009 | 1 | The default order of results is by rating, from highest to lowest | A clear basic sorting for most guests | SR-006 | Guest |
| FR-G-010 | 1 | The hotel card shows the total price for the whole period, a photo of the main room and the distance to the city centre in a straight line; the parking status and the free cancellation date are always shown. If the room photo is absent or failed to load, the reception photo or the general hotel photo is shown, and if these are also absent — the placeholder "Room photo requested from the hotel". If the hotel has no coordinates, "Distance to be confirmed" is shown instead of the distance | The guest compares options already in the list without opening each hotel | SR-007 | Guest |
| FR-G-011 | 2 | The transition from the hotel card on the results page to the hotel page is done with one click | Fewer steps to the hotel page | SR-008 | Guest |
| FR-G-012 | 1 | Recommended hotels are placed at the top of the list and marked with the label "Recommended by Travel Mate"; the label is kept for any sorting. With equal ratings, recommended hotels are ordered by total price, from cheapest to most expensive | Offers that are favourable for the platform receive display priority | SR-009 | Business owner, Guest, Partner hotels |
| FR-G-013 | 1 | "Only 1 room left" is formed on the basis of current availability data, "Best price" — by the sign transmitted by the hotel's external API; the hotel is responsible for the accuracy of the sign. Labels are shown only when the data is current | Labels must correspond to reality, otherwise legal and reputational risks arise | SR-010 | Guest, Business owner |
| **Filtering** | | | | | |
| FR-G-014 | 1 | Price per night filter — a slider with a minimum and maximum value; the filter compares the price for one night | Budget is one of the main selection criteria | SR-011 | Guest |
| FR-G-015 | 2 | Filter rating 8+: only hotels with a rating of at least 8 are shown | Allows hotels with low scores to be filtered out | SR-012 | Guest |
| FR-G-016 | 2 | Filter "Free cancellation": only hotels with free cancellation are shown; the date until which cancellation is free is given according to the hotel's time zone | Reduces the guest's financial risk when changing plans | SR-013 | Guest |
| FR-G-017 | 2 | Filter "Wi-Fi": only hotels with Wi-Fi are shown | One of the basic criteria for many guests | SR-014 | Guest |
| FR-G-018 | 2 | Filter "Parking": only hotels with parking are shown; the type of parking (paid or free) is indicated on the card | Important for guests who arrive by car | SR-015 | Guest |
| FR-G-019 | 2 | Meals filter: hotels with the selected type of meals, including breakfast, are shown | Meals are a frequent criterion when comparing prices | SR-016 | Guest |
| FR-G-020 | 2 | Star rating filter: one or several values can be selected; the option "no stars" — hotels for which no category is specified | A class criterion familiar to guests | SR-017 | Guest |
| FR-G-021 | 2 | Filters work together according to the AND logic: hotels that match the search parameters and all selected filters are shown. The "Reset all filters" button returns them to the initial state. Examples: Wi-Fi and parking — the hotel must have both amenities; 4 and 5 stars — either of the two categories is suitable; breakfast and half board — any of the selected options is suitable | The guest combines several criteria and quickly returns to the full list of results | SR-018 | Guest |
| FR-G-022 | 1 | If there are no hotels for the selected parameters and filters, the message "No hotels were found for your search. Please change your search parameters and try again" is shown; the scenario is recorded in the log | Keeps the guest on the platform instead of an empty screen; records the scenario "search without results" | SR-018, SR-028 | Guest, Business owner |
| **Sorting** | | | | | |
| FR-G-023 | 1 | Sorting by price: from cheapest to most expensive (total cost for the whole period including taxes and fees) | One of the main ways to compare options | SR-019 | Guest |
| FR-G-024 | 2 | Sorting by rating (ascending and descending) | An alternative way to choose by quality | SR-019 | Guest |
| FR-G-025 | 2 | Sorting by distance to the centre: from nearest to farthest; straight-line distance from the hotel's coordinates to the city centre | Important for guests who need to be close to the centre | SR-019 | Guest |
| FR-G-026 | 2 | When any filter changes, the selected sorting is kept; new filters are applied after "Search" is pressed | The guest does not have to select the sorting again after each change of filters | SR-022 | Guest |
| FR-G-027 | 2 | Only one sorting is active at a time; selecting a new one replaces the previous one | Excludes an ambiguous order of results | SR-019 | Guest |
| **Additional features** | | | | | |
| FR-G-028 | 2 | The "Show on map" button is displayed on the hotel card on the results page and on the hotel page. If the map service is unavailable, the button is hidden | The guest sees the location of the hotel relative to the places they need | SR-024 | Guest |
| **Search history and saving** | | | | | |
| FR-G-029 | 3 | The system keeps the guest's search history for the last 30 days. When a search is opened from history, the results as of the moment of the search are shown; prices and availability are not updated | The guest quickly returns to previous queries | SR-025 | Guest |
| FR-G-030 | 3 | The guest can save a search in the personal account. When a search is moved to "Saved search", it is removed from history | Retention: the guest returns to the search of interest | SR-026 | Guest |
| FR-G-031 | 3 | The guest can change the dates in a saved search and get updated results. A saved search cannot be overwritten: new dates are saved only as a new search | A saved search can be used for another period without re-entering the parameters | SR-027 | Guest |
| FR-G-033 | 3 | The guest can rename a saved search in the "Saved search" folder | The guest distinguishes saved searches and quickly finds the needed one | SR-027 | Guest |
| FR-G-034 | 3 | Hotels that do not match the conditions of a saved search for the new dates (price or availability) are shown in grey with the reason for the mismatch | The guest immediately sees which hotels do not suit the new dates | SR-027 | Guest |
| FR-G-035 | 3 | No more than 20 searches are saved in the "Saved search" folder; when the limit is reached, saving does not take place and the message "The limit of saved searches has been reached. If you want to save this search, delete one or more of the previous ones" is shown | Limits the storage volume and allows the folder to be managed | SR-027 | Guest |
| **General requirements** | | | | | |
| FR-G-032 | 2 | The guest selects the display currency of prices and the language version of the interface with the switchers in the top right corner of the home page. Currencies: hryvnia, US dollar, euro, pound sterling, zloty; the default is the US dollar. Languages: Ukrainian, English, German, French, Spanish, Polish; the default is English. Prices are displayed in whole units of the selected currency | Entering new markets through multi-currency and multi-language support | SR-029 | Guest, Business owner |
| **Security requirements** | | | | | |
| FR-S-002 | 1 | Data on margins and the terms of partner agreements are not transferred to the front end and are not displayed to the guest | Commercial terms are confidential information of the platform and its partners | SR-009 | Business owner, Partner hotels |
| **Reporting requirements** | | | | | |
| FR-R-001 | 1 | The system logs searches without results: destination, dates, composition of guests (adults and children), applied filters, currency, language, date and time of the request. The guest's personal data (name, e-mail) is not recorded | Business owner: data on unmet demand is needed to expand the hotel base in under-supplied segments | SR-028 | Business owner |
| FR-R-004 | 3 | The system generates a report on conversion from search to booking for the selected period, broken down into: recommended / other hotels, hotels with marketing tags / without tags | Allows the contribution of recommendations and tags to the growth of conversion from 3% to 5% to be assessed | SR-009, SR-010 | Business owner |

## Non-functional requirements

Non-functional requirements define the characteristics of the solution's quality (speed, data relevance, reliability, usability) and are linked to the stakeholder requirements.

| **ID** | **Requirement** | **Implements SR** |
|---|---|---|
| NFR-001 | The time from pressing "Search" to the display of the first 20 hotel cards and the total number of hotels found — no more than 2 seconds for 95% of requests under normal load | SR-002 |
| NFR-002 | The time to update results after pressing "Search", taking into account the selected filters or sorting — no more than 2 seconds for 95% of requests | SR-011–SR-019, SR-022 |
| NFR-003 | The time for autocomplete hints to appear — no more than 300 ms after each character is entered, starting from the second | SR-001 |
| NFR-004 | The calculation of recommended hotels and marketing tags is performed within the time specified in NFR-001 and does not increase the time to display results | SR-002, SR-009, SR-010 |
| NFR-005 | The indicators of NFR-001 and NFR-002 are maintained under a load 3 times higher than the average normal load (the peak value is to be specified with the business owner) | SR-002 |
| NFR-006 | The availability of rooms and prices in the search results correspond to the Channel Manager / hotel API data at the time of the search; a repeated check is performed when the hotel page is opened (NFR-008) | SR-004, SR-010 |
| NFR-007 | The "Only 1 room left" label is formed on availability data obtained no earlier than 2 seconds before display; for older data the label is not shown. The "Best price" label is formed by the sign transmitted by the hotel's external API; the system does not check freshness, the hotel is responsible for the accuracy | SR-010 |
| NFR-008 | A repeated check of room availability when moving to the hotel page is performed in no more than 1 second | SR-008 |
| NFR-009 | The NBU rate for the day of the search is updated at least once a day | SR-029 |
| NFR-010 | Availability of the search module — at least 99.5% per month | SR-002, SR-004 |
| NFR-011 | A failure of an external service does not interrupt the search: if the map service is unavailable, the results list works and the "Show on map" button is hidden; if the NBU rate is unavailable, the last received rate is used | SR-024, SR-029 |
| NFR-012 | New currencies and languages are added through settings and reference data without changing the program code | SR-029 |
| NFR-013 | The search and results interface is adaptive and displays correctly on screens from 320 px wide; all search, filter and map functions are available on mobile devices | SR-001, SR-002, SR-018, SR-024 |
| NFR-014 | The size of the tap area of controls on mobile devices — at least 44×44 px | SR-001, SR-005, SR-011, SR-024 |
| NFR-015 | The module supports the two latest versions of the Chrome, Safari, Firefox and Edge browsers, as well as Safari on iOS and Chrome on Android | SR-001, SR-002, SR-024 |
| NFR-016 | Data exchange between the client, the search module and external systems is performed over a secure HTTPS protocol (TLS 1.2 and above) | SR-004, SR-010 |
| NFR-017 | Logs of searches without results, the log of changes to recommendation settings and the log of displays of marketing tags are kept for at least 12 months | SR-028, SR-009, SR-010 |
| NFR-018 | Opening the next batch of 20 hotels with the "Show more" button — no more than 2 seconds for 95% of requests under normal load | SR-002 |

## List of abbreviations

| **Abbreviation** | **Full form** |
|---|---|
| BRD | Business Requirements Document — business requirements document |
| API | Application Programming Interface — a programming interface for data exchange between systems |
| SR | Stakeholder Requirement — a requirement of a stakeholder |
| FR | Functional Requirement — a functional requirement |
| NFR | Non-Functional Requirement — a non-functional requirement |

## Glossary

| **Term** | **Definition** |
|---|---|
| Conversion from search to booking | Share of search sessions that end with a confirmed booking |
| Channel Manager | A system that synchronises the availability of rooms and the price of a hotel between booking platforms |
| Rating | A hotel's rating based on guest reviews; a single term in the interface and documentation |
| Recommended hotels | Hotels selected by the recommendations module on the basis of margin and partner agreements, which match the guest's search parameters and filters and have free rooms for the selected dates. They are marked with the label "Recommended by Travel Mate" and are displayed at the top of the list for any sorting |
| Label "Recommended by Travel Mate" | A green label on the card of a recommended hotel that is kept for any sorting of results |
| Marketing tag | A label on the hotel card ("Only 1 room left", "Best price") formed on the basis of current data on room availability and price |
| Results batch | A group of 20 hotels that is displayed in the results list and opened with the "Show more" button |
| Hotel card | An element of the results list with the price for the whole period, a photo of the main room, the distance to the centre and marketing tags |
| Child | A guest who has not turned 18 years old on the check-out date from the hotel |
