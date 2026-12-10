# TASK

Right now, we're looking for leads. The OFFER is (refer to OFFER), and the ICP is (refer to ICP).

Can you outline a data pipeline that leverages Apify actors to identify the ICPs that are ready for my OFFER now (or within the next month or two)? Outline the flow of Apify data scrapers and provide the relevant JSON input configs for the Apify actors as we move through the pipeline.

I'll use the relevant JSON input configs to manually trigger the Apify actors myself. And I'll give you the data that you need from Apify as we move through the overall pipeline. I would like to manually trigger each Apify actor to understand the intermediate steps and costs of the pipeline.

I optionally included some signals (refer to SIGNALS) that I already know of, but if you know of better ones based on what converts the highest for my OFFER and ICP, please advise.

# OFFER

Specified here OR refer to ./config/offer.md

# ICP

Specified here OR refer to ./config/icp.md

# SIGNALS

Specified here OR refer to ./config/signals.md

# FINAL FORMAT

Deliver the top, most-likely to convert leads in a csv called `final_list.csv`, sorted by score (highest-to-lowest), with:

- name
- title
- company
- score (0-100)
- evidence for buying triggers (with sources)
- why now is a good time to reach out
- email
- phone
- preferred outreach channels (in order)
- additional contact details

# ADDITIONAL GUIDELINES

I am looking to build a relatively small lead list that delivers about 10-25 leads in the final list first, so that I can validate the pipeline is generating sensible results for my OFFER and ICP. Pay particular attention to the costs along the way so that we are very efficient in terms of time and money. We don't want to be so cost-efficient that we're not validating the overall pipeline properly, but we don't want to be wasteful.

Once the smaller lead list proves to be working, I will later scale the lead pipeline up. First, we validate on a small, but sufficient, amount of data. Then we scale it up later.

Keep the organization of all the files and folders in this project very organized as we move through the pipeline, so that I can very easily understand what I'm looking at at any point in time.
