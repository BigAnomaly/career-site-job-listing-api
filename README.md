[Career Site Job Listing API](https://apify.com/fantastic-jobs/career-site-job-listing-api?fpr=data)

Check out our instruction video on how to add jobs automatically to your job board:

[Video](https://www.youtube.com/embed/p96zMGQdKUU?enablejsapi=1&rel=0)

The perfect actor for job boards requiring high quality jobs, every week, day, or hour!
We scrape data from 54 ATS Platforms, which covers over 175k company career sites. Jobs are stored in our database and enriched with AI and LinkedIn company profiles.
We typically index over 1.8 million jobs every month

The maximum number of jobs per run is 5,000. If you wish to go over this number, please reach out to us!

Jobs in this Actor are solely from Career Sites / ATS platforms, allowing your users to directly apply with the employer without the need of a 3rd party.

- Do you love this Actor? Please leave a review!
- Any issues or feedback? [Please create an issue!](https://apify.com/fantastic-jobs/career-site-job-listing-api/issues/open)

## Difference between this Actor and the Career Site Job Listing **Feed**

- **This Actor is incremental en contains new jobs posted/indexed during a set time frame (1 hour, 24 hours, 1 week).** It comes with a [companion Actor](https://apify.com/fantastic-jobs/expired-jobs-api-for-career-site-job-listing-api) for expired jobs.
- This Actor works well for a multitude of applications that require fresh jobs like advanced job boards, lead gen and more.
- **The [Career Site Job Listing Feed](https://apify.com/fantastic-jobs/career-site-job-listing-feed) contains all active jobs from the last 6 months** every time your run the actor (up to your configured limit).
- The [Career Site Job Listing Feed](https://apify.com/fantastic-jobs/career-site-job-listing-feed) works well with job board software requiring an active XML feed with auto-deletion once a job is removed from the feed.

**If you like this actor, please have a look at our [LinkedIn Jobs API!](https://apify.com/fantastic-jobs/advanced-linkedin-job-search-api)** We deduplicate between these actors!

## The Data

We currently have jobs for the following ATS:

|  |  |  |
| --- | --- | --- |
| ADP | ApplicantPro | Ashby |
| BambooHR | Breezy HR | CareerPlug |
| Comeet | CSOD | Dayforce |
| Dover | Eightfold | FirstStage |
| Freshteam | Gem | GoHire |
| Greenhouse | HiBob | HireBridge |
| HireHive | Hireology | HiringThing |
| iCIMS | iSolved | JazzHR |
| Jobvite | JOIN.com | Kula |
| Lever.co | Manatal | Oraclecloud |
| PageUp | Paradox | Paycom |
| Paycor | Paylocity | Personio |
| Phenompeople | Pinpoint | Polymer |
| Recruitee | Recooty | Rippling |
| Rival | SmartRecruiters | SuccessFactors |
| Taleo | TeamTailor | Trakstar |
| TriNet | UltiPro | WeRecruit |
| Workable | Workday | Zoho Recruit |

In addition, we currently have jobs for the following organizations not using an ATS:

- Apple
- Microsoft
- Amazon
- Meta
- Google

Missing an organization? Please let us know and we might be able to add it to the database

The number of jobs per country are estimated to be the following. Please send us a message if your country is not in the list:

| Country | No. Jobs per month | Country | No. Jobs per month |
| --- | --- | --- | --- |
| United States | 1.5m-1.9m | India | 120k-140k |
| United Kingdom | 100k-120k | Canada | 95k-120k |
| France | 55k-70k | Germany | 55k-65k |
| Australia | 27k-35k | Mexico | 26k-32k |
| Spain | 24k-30k | Philippines | 20k-25k |
| Brazil | 18k-22k | Italy | 17k-21k |
| Netherlands | 17k-20k | China | 15k-18k |
| Sweden | 14k-17k | Poland | 14k-16k |
| United Arab Emirates | 14k-16k | Singapore | 13k-15k |
| Malaysia | 12k-14k | South Africa | 10k-12k |
| Ireland | 9k-11k | Finland | 9k-10k |
| Switzerland | 7k-10k | Colombia | 7k-9k |
| Belgium | 6k-8k | Japan | 6k-8k |
| Portugal | 6k-8k | Austria | 5k-7k |
| New Zealand | 5k-7k | Indonesia | 5k-6k |
| Thailand | 5k-6k | Saudi Arabia | 5k-6k |
| Romania | 5k-6k | Argentina | 4k-5k |
| Israel | 4k-5k | Greece | 4k-5k |
| Hungary | 4k-5k | Vietnam | 4k-5k |
| Taiwan | 4k-5k | Egypt | 4k-5k |
| Denmark | 4k-5k | Chile | 3k-4k |
| Czechia | 3k-4k | Turkey | 3k-4k |
| Norway | 3k-4k | Costa Rica | 3k-4k |
| Qatar | ~3k | Bulgaria | ~3k |

## Technical Details

- This Actor calls a database that includes ATS and career site jobs indexed during the last hour, day, week, or 6 months (for backfill purposes)
- You may choose a time range using the 'Time Range' paramater. Pleae note that there are slight differences between the ranges:

**1h:** Includes jobs that have been indexed by our systems during the last hour. These jobs can be older than 1 hour, for example a new ATS customer or a reposted job.

**24h:** Includes jobs that have been indexed by our systems during the last 24 hours. These jobs can be older than 1 hour, for example a new ATS customer or a reposted job.

**7d:** Includes jobs that have been indexed by our systems during the last 7 days. These jobs can be older than 7 days, for example a new ATS customer or a reposted job.

**6m:** Includes jobs that have been posted during the last 6 months.

- The job data is returned in our APIs with a one hour delay. For example, if a job is posted at 06:00 UTC, it will appear between 07:00 and 08:00 UTC
- Our scrapers run continuously. We typically add a new job to our database within 3 hours of posting!
- All jobs are checked on expiry once per day. You can use our [companion Actor](https://apify.com/fantastic-jobs/expired-jobs-api-for-career-site-job-listing-api) to retrieve a daily list of expired jobs. The cost of using the companion actor is $20 per month.
- We will add new ATS platforms regularly, please check every once in a while if you apply filters on 'ats'.
- All jobs in the database are unique based on their URL. However, organizations occasionally create duplicates themselves. More commonly, organizations sometimes create the same job listing for multiple cities or states. If you wish to create a rich and unique dataset, we recommend further deduplication on title + organization, or title + organization + locations
- BETA Feature. We extract useful job details from the description with an LLM. We are currently enriching over 99.9% of all jobs. Please note that our enrichment is a simple one-shot prompt on each job description, so there might be some errors.
- BETA Feature. We attempt to map every job to a LinkedIn Company profile, bringing in useful data like the number of employees, industry, and more. Please note that this enrichment is AI assisted, so there might be some errors. We've measured accuracy at 99%. Over 95% of jobs include LinkedIn Company data.
- Domain Derived. Since ATS platforms don’t always include the domain or homepage of the company, we’ve developed a system to identify the company’s domain. This can be very helpful to do further analysis and enrichments. The accuracy is ~98%

## FAQ

**Wait, this isn't a scraper?**

Technically, no, or yes?
We scrape all jobs in the backend, and you're accessing our database with scraped jobs with a small delay. This is a much more reliable system since we're targeting over 175,000 companies career sites across 54 ATS platforms. This also allows us to enrich and derive data before sharing it with you, adding more value per job!

**I wish to retrieve a feed of active jobs, is this possible?**

A: Your use case is likely more suited for our Feed Actor, which has a more friendly price for this purpose: [https://apify.com/fantastic-jobs/career-site-job-listing-feed](https://apify.com/fantastic-jobs/career-site-job-listing-feed)

**Can I see how many jobs will be returned for my query**
Not at the moment, please test with the free plan or create an issue and we'll have a look for you! Make sure to include all parameters.

**How can I retrieve a XML with the jobs from my latest run?**

- Follow the documentation to create a saved task: [https://docs.apify.com/platform/actors/running/tasks](https://docs.apify.com/platform/actors/running/tasks)
- Create a schedule for the task: [https://docs.apify.com/platform/schedules](https://docs.apify.com/platform/schedules)
- Copy the following endpoint to access the latest succesfull run from your scheduled task:

- Replace *task-id* with the the id of your task, which is the last string of characters in the task's url:
![Screenshot showing task ID location](https://images.apifyusercontent.com/lHv2cUUCPjvc5Algyyuv94BSlARgdsVVde2NbctX6FY/w:1800/cb:1/aHR0cHM6Ly9taGlxd3RlaHNtb3Jxd2V3eHZxeC5zdXBhYmFzZS5jby9zdG9yYWdlL3YxL29iamVjdC9wdWJsaWMvRmFudGFzdGljLUpvYnMvL1NjcmVlbnNob3QlMjAyMDI1LTA2LTIwJTIwMTEwOTQ3LnBuZw.webp)
- Replace *apiKey* with your api key. You can find your API key at 'Settings' --> 'API & Integrations'

`https://api.apify.com/v2/actor-tasks/*task-id*/runs/last/dataset/items?token=*apiKey*&format=xml&status=SUCCEEDED`

You can export in several formats, not just XML. Please see the documentation for more information:

[https://docs.apify.com/api/v2/actor-task-runs-last-get](https://docs.apify.com/api/v2/actor-task-runs-last-get)

[https://docs.apify.com/api/v2/dataset-items-get](https://docs.apify.com/api/v2/dataset-items-get)

## Input Parameters

### Maximum Jobs

The maximum number of jobs that can be retrieved in a single run. Must be between 10 and 5,000.

Please set the memory to 512 for runs above 2,000 jobs!

### Search Parameters

Our search parameters allow you to include or exclude jobs based on keywords. You may include :* for prefix matching (e.g., 'Soft:*' will match 'Software', 'Softball', etc.)

Location search uses phrase matching, so you must use the exact 'City, State/Region, Country' format. All locations use English names (e.g., 'Munich' not 'München', 'Bavaria' not 'Bayern'). For the UK, use the constituent country as the state (e.g., 'London, England, United Kingdom', 'Edinburgh, Scotland, United Kingdom'). For the US, use the full state name (e.g., 'New York, New York, United States', 'San Francisco, California, United States'). You can also search by just a country (e.g., 'United Kingdom') or a city (e.g., 'London'). Do not use abbreviations (NY, US, UK). If anything is unclear or you're unsure about the correct format for a location, please [create an issue](https://apify.com/fantastic-jobs/career-site-job-listing-api/issues/open).

WARNING. The description searches are VERY intensive and at risk of time-out. Please be very specific, limit your searches to a handful of keywords, and combine with one of the other searches, preferably titleSearch. If you receive errors while using descriptionSearch or descriptionExclusionSearch, please reach out to us. We're here to

- `titleSearch`: Terms to search in job titles
- `titleExclusionSearch`: Terms to exclude from job titles
- `locationSearch`: Terms to search in job locations
- `locationExclusionSearch`: Terms to exclude from job locations
- `descriptionSearch`: Terms to search in job descriptions (includes title)
- `descriptionExclusionSearch`: Terms to exclude from job descriptions (includes title)
- `organizationSearch`: Terms to search in organization names
- `organizationExclusionSearch`: Terms to exclude from organization names

### Domain Filter

Alternative for organizationSearch. Allows filtering on company domain instead of searching on name. Requires an exact match.

- `domainFilter`: Domains to include
- `domainExclusionFilter`: Domains to exclude

### Description Type

Type of description to fetch. Options:

- `text`: Plain text description
- `html`: HTML formatted description

### Remote

Filter for remote jobs only. Set to false to include all jobs. This filter is very sensitive and will include jobs that have 'remote' in the title, description, or location. Use AI Work Arrangement filter for more precise results.

### ATS

Array of ATS platforms to filter by. Available options:

- `adp`, `applicantpro`, `ashby`, `bamboohr`, `breezy`, `careerplug`, `comeet`, `csod`, `dayforce`, `dover`, `eightfold`, `firststage`, `freshteam`, `gem`, `gohire`, `greenhouse`, `hibob`, `hirebridge`, `hirehive`, `hireology`, `hiringthing`, `icims`, `isolved`, `jazzhr`, `jobvite`, `join.com`, `kula`, `lever.co`, `manatal`, `oraclecloud`, `pageup`, `paradox`, `paycom`, `paycor`, `paylocity`, `personio`, `phenompeople`, `pinpoint`, `polymer`, `recruitee`, `recooty`, `rippling`, `rival`, `smartrecruiters`, `successfactors`, `taleo`, `teamtailor`, `trakstar`, `trinet`, `ultipro`, `werecruit`, `workable`, `workday`, `zoho`

### ATS Exclusion Filter

Array of ATS platforms to exclude. This allows you to filter out jobs from specific ATS platforms.

### Remove Agency Jobs

- `removeAgency`: Filter out recruitment agencies

### Date Posted After

Filter jobs posted on or after a specific date using the `datePostedAfter` parameter.

> **Warning**, several ATS don't include time and default to 00:00. Filter without time or don't use this parameter at all to be on the safe side.
> We don't recommend using this parameter if you retrieve jobs on a regular interval with the 1h/24h/7d time range.

- `datePostedAfter`: A date or datetime string in UTC. Examples:

- Date only: `'2025-01-01'`
- With time: `'2025-01-01T14:00:00'`

> **Please keep in mind** that the jobs posted date/time is UTC and there's a 1 to 2 hour delay before jobs appear on this API. Please be wary of duplicate jobs when using this filter.

### AI Filters

- `includeAi`: BETA Feature: Include AI enriched fields. We enrich jobs with AI to retrieve relevant data from the job description. Please note that this performed with a one-shot prompt, so there might be some errors. We enrich over 99.9% of all jobs.
- `aiEmploymentTypeFilter`: BETA Feature: Filter by employment type. Available options: `FULL_TIME`, `PART_TIME`, `CONTRACTOR`, `TEMPORARY`, `INTERN`, `VOLUNTEER`, `PER_DIEM`, `OTHER`
- `aiWorkArrangementFilter`: BETA Feature: Filter by work arrangement. Remote OK = remote with an office available. Remote Solely = remote with no office available. Include both to include all remote jobs. Available options: `On-site`, `Hybrid`, `Remote OK`, `Remote Solely`
- `aiHasSalary`: BETA Feature: Filter for jobs with salary information only. Set to false to include all jobs. Results include jobs that have either an AI enriched salary or a raw salary (discovered in the job posting schema).
- `aiExperienceLevelFilter`: BETA Feature: Filter by years of experience. Available options: `0-2`, `2-5`, `5-10`, `10+`
- `aiVisaSponsorshipFilter`: BETA Feature: Filter for jobs offering visa sponsorship only. Set to false to include all jobs.
- `aiTaxonomiesFilter`: BETA Feature: Filter by AI taxonomies. This filter is quite broad.
Available options: Technology, Healthcare, Management & Leadership, Finance & Accounting, Human Resources, Sales, Marketing, Customer Service & Support, Education, Legal, Engineering, Science & Research, Trades, Construction, Manufacturing, Logistics, Creative & Media, Hospitality, Environmental & Sustainability, Retail, Data & Analytics, Software, Energy, Agriculture, Social Services, Administrative, Government & Public Sector, Art & Design, Food & Beverage, Transportation, Consulting, Sports & Recreation, Security & Safety
- `aiTaxonomiesPrimaryFilter`: BETA Feature: Filter by primary AI taxonomy. This filter will select jobs based on their primary AI Taxonomy
- `aiTaxonomiesExclusionFilter`: BETA Feature: Exclude jobs by AI taxonomies.
- `populateAiRemoteLocation`: If enabled, populates `ai_remote_location` with `locations_derived` when `ai_remote_location` is empty. Useful for normalizing location data.
- `populateAiRemoteLocationDerived`: If enabled, populates `ai_remote_location_derived` with `locations_derived` when `ai_remote_location_derived` is empty. Useful for normalizing location data.

### LinkedIn Filters

- `includeLinkedIn`: BETA Feature: Include LinkedIn company data. We use AI to map each job to a LinkedIn organization. This is a beta so there might be some errors. We map over 95% of all jobs with 99% accuracy.
- `liIndustryFilter`: BETA Feature: Filter by LinkedIn industries. You can find an overview on our website: [LinkedIn Industries](https://fantastic.jobs/article/linkedin-industries)
- `liOrganizationEmployeesLte`: BETA Feature: Maximum number of employees in the company. Must be greater than or equal to 0.
- `liOrganizationEmployeesGte`: BETA Feature: Minimum number of employees in the company. Must be greater than or equal to 0.

## Output Schema

### **Output Fields**

| Name | Description | Type |
| --- | --- | --- |
| id | The job's internal ID. Used for expiration | text |
| title | Job Title | text |
| organization | Name of the hiring organization | text |
| organization_url | URL to the organization's page | text |
| organization_logo | URL to the organization's logo | text |
| date_posted | Date & Time of posting | timestamp |
| date_created | Date & Time of indexing in our systems | timestamp |
| date_validthrough | Date & Time of expiration, is null in most cases | timestamp |
| locations_raw | Raw location data, per the [Google for Jobs requirements](https://developers.google.com/search/docs/appearance/structured-data/job-posting#job-posting-definition) | json[] |
| locations_alt_raw | Complimentary raw location field for ATS with limited location data, currently only in use for Workday | text[] |
| locations_derived | Derived location data, which is the raw data (locations_raw or location_requirements_raw) matched with a database. This is the field where you search locations on. | text[] [{city, admin (state), country}] |
| location_type | To identify remote jobs: 'TELECOMMUTE' per the [Google for Jobs requirements](https://developers.google.com/search/docs/appearance/structured-data/job-posting#job-posting-definition) | text |
| location_requirements_raw | Location requirement to accompany remote (TELECOMMUTE) jobs per the [Google for Jobs requirements](https://developers.google.com/search/docs/appearance/structured-data/job-posting#job-posting-definition). | json[] |
| salary_raw | raw Salary data per the [Google for Jobs requirements](https://developers.google.com/search/docs/appearance/structured-data/job-posting#job-posting-definition) | json |
| employment_type | Types like 'Full Time", "Contract", "Internship" etc. Is an array but most commonly just a single value. | text[] |
| url | The URL of the job, can be used to direct traffic to apply for the job | text |
| source | the source ATS or career site | text |
| source_type | either 'ats' or 'career-site' | text |
| source_domain | the domain of the career site | text |
| description_text | plain text job description - if included | text |
| description_html | raw HTML job description - if included | text |
| cities_derived | All cities from locations_derived | json[] |
| regions_derived | All regions/states/provinces from locations_derived | json[] |
| countries_derived | All countries from locations_derived | json[] |
| timezones_derived | Timezones derived from locations_derived | json[] |
| lats_derived | lats derived from locations_derived | json[] |
| lngs_derived | lngs derived from locations_derived | json[] |
| remote_derived | jobs flagged as remote by inclusion of the word 'remote' in title, description, raw location, and the offical google jobs 'TELECOMMUTE' schema | bool |
| domain_derived | We use AI to discover the domain of the employer's main website. The accuracy of this field is ~98% | text |

### **AI Output Fields**

BETA Feature

Set include_ai to true to include the fields in this table
These fields are derived from the text with an LLM and might contain mistakes.

| Name | Description | Type |
| --- | --- | --- |
| ai_salary_currency | The salary currency | text |
| ai_salary_value | The salary value, if there's a single salary with no salary range | numeric |
| ai_salary_minvalue | The salary minimum salary in a range | numeric |
| ai_salary_maxvalue | The salary maximum salary in a range | numeric |
| ai_salary_unittext | If the salary is per HOUR/DAY/WEEK/MONTH/YEAR | text |
| ai_benefits | An array with other non-salary benefits mentioned in the job listing | text[] |
| ai_experience_level | years of experience required, one of: 0-2, 2-5, 5-10, or 10+ | text |
| ai_work_arrangement | Remote Solely/Remote OK/Hybrid/On-site. Remote solely is remote without an office available, Remote OK is remote with an optional office. | text |
| ai_work_arrangement_office_days | when work_arrangement is Hybrid, returns the number of days per week in office | bigint |
| ai_remote_location | When remote but only in a certain location, returns the location | text[] |
| ai_remote_location_derived | Derived remote location data, which is the raw data (ai_remote_location) matched with a database of locations. This is the same database as the locations_derived field. | text[] |
| ai_key_skills | An array of key skills mentioned in the job listing | text[] |
| ai_hiring_manager_name | If present, the hiring manager name | text |
| ai_hiring_manager_email_address | If present, the hiring manager's email address | text |
| ai_core_responsibilities | A 2-sentence summary of the job's core responsibilities | text |
| ai_requirements_summary | A 2-sentence summary of the job's requirements | text |
| ai_working_hours | The number of required working hours. Defaults to 40 if not mentioned | bigint |
| ai_employment_type | One or more employment types as derived from the job description: FULL_TIME/PART_TIME/CONTRACTOR/TEMPORARY/INTERN/VOLUNTEER/PER_DIEM/OTHER | text[] |
| ai_job_language | The language of the job description | text |
| ai_visa_sponsorship | Returns true if the job description mentions Visa sponsorship opportunities | boolean |
| ai_keywords | An array of AI extracted keywords from the job description | text[] |
| ai_taxonomies_a | An array of AI assigned taxonomies for the job | text[] |
| ai_education_requirements | An array of AI extracted education requirements from the job description | text[] |

### **LinkedIN Company Output Fields**

BETA Feature

Set include_li to true to include the fields in this table
These fields are matched to the job company with AI and might contain mistakes.

| Name | Description | Type |
| --- | --- | --- |
| linkedin_org_employees | the number of employees within the job's company according to LI | int |
| linkedin_org_url | url to the company page | text |
| linkedin_org_size | the number of employees within the job's company according to the company | text |
| linkedin_org_slogan | the company's slogan | text |
| linkedin_org_industry | the company's industry. This is a fixed list that the company can choose from, so could be useful for classification. Keep in mind that this is in the language of the company's HQ | text |
| linkedin_org_followers | the company's followers on LI | int |
| linkedin_org_headquarters | the company's HQ location | text |
| linkedin_org_type | the company's type, like 'privately held', 'public', etc | text |
| linkedin_org_foundeddate | the company's founded date | text |
| linkedin_org_specialties | a comma delimited list of the company's specialties | text[] |
| linkedin_org_locations | the full address of the company's locations | text[] |
| linkedin_org_description | the description of the company's linkedin page | text |
| linkedin_org_recruitment_agency_derived | If the company is a recruitment agency, true or false. We identify this for each company using an LLM. The accuracy may vary and job boards might be flagged as false. | bool |
| linkedin_org_slug | The slug is the company specific part of the url. For example the slug in the following url is 'tesla-motors': [https://www.linkedin.com/company/tesla-motors/](https://www.linkedin.com/company/tesla-motors/) | text |