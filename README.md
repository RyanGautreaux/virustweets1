# virustweets1: Coronavirus tweet IDs, 2020

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24957650.svg)](https://doi.org/10.5281/zenodo.24957650)

Tweet IDs and timestamps for 450,617 unique tweets about the coronavirus, collected with the rtweet package in R using the search terms "coronavirus", "Covid-19" and "sars-cov-19", with retweets excluded (collection steps below).

| File | Unique tweet IDs | Collected |
|---|---|---|
| `virustweets.csv` | 345,898 | May 2–27, 2020 |
| `covdates.csv` | 104,719 | July 17 – August 5, 2020 |

Each row has two columns, `status_id` and `created_at`. The files contain some repeated rows from overlapping searches; the counts above are unique IDs, and the two files do not overlap.

Only IDs and timestamps are shared, the form in which X (formerly Twitter) allows tweet collections to be passed on for research. Full tweets can be retrieved ("hydrated") from the IDs where X API access allows; deleted or protected tweets will not come back.

**License:** CC BY 4.0 (see `LICENSE.md`).

## Original collection notes

Here are two different files that provide the dates and IDs for searches using RTWEET package on RSTUDIO using key terms  "coronavirus", "Covid-19", "sars-cov-19" 


tweet date and ID only for github, original tweets available @ryanjgautreaux gmail.com

here is exactly what I did:
######################### RTWEET - can also be used for REST-API and not only streaming
## install rtweet from CRAN
install.packages("rtweet")
install.packages("rlang")
install.packages("pillar")

## load rtweet package
library(rtweet)
library(rlang)
library(pillar)

# authorizing
create_token(
  app = "Covid neural models", ###  <---------------- Add yours here 
  consumer_key = "your consumer key", ###  <---------------- Add yours here 
  consumer_secret = "abrahadabra", ###  <---------------- Add yours here 
  access_token = "", ###  <---------------- Add yours here 
  access_secret = "") ###  <---------------- Add yours here 


tweetscoronavirus1.df <- search_tweets(
  "coronavirus", n = 17999,  retryonratelimit = TRUE, include_rts = FALSE)
etc.

## Citation

Gautreaux, R. J. (2026). *virustweets1: Coronavirus tweet IDs and timestamps, May and July–August 2020* [Data set]. Zenodo. https://doi.org/10.5281/zenodo.24957650
