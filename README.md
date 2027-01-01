# EdgePaper-Dataset

This repository provides the datasets used in the experimental evaluation of our paper.

## Files

| File | Content | Used as |
|------|---------|---------|
| `data/CreateTaxi.zip` | GPS trajectories from the Shanghai taxi dataset, 20 February 2007 | User mobility |
| `data/BS_station.zip` | Shanghai Telecom dataset | Base station (BS) locations |
| `data/lastfm-dataset-1k.snappy.parquet` | Listening histories of 992 users from LastFM-1K | Content requests |

## Preprocessing

- The BS coordinates are converted from BD-09 to WGS-84 to match the taxi trajectories.
- Of the 2,109 taxis, 637 are retained based on their presence within BS coverage in at least 8 of the 15 hourly slots from 07:00 to 22:00. The evaluation uses three BSs, each with a coverage radius of 2000 m.
- Of the 992 LastFM users, 514 are retained based on a minimum of 120 requests for the 200 most requested tracks.
- Each listening history is split chronologically into a training set (90%) and a test set (10%).
- The content library consists of the most requested tracks in the training sets (500 by default). Requests for other tracks are skipped.

## Simulated users

In each run, 500 trajectories and 500 listening histories are randomly selected and paired on a one-to-one basis. Each pair forms a simulated user. All methods share the same pairing within a run. A new pairing is generated for each run.

- **Location:** The GPS observation within BS coverage closest to the midpoint of each hour.
- **Requests:** The LastFM timestamps are discarded, and the original request order is preserved. Each user issues the next request in their listening history once per hour when within BS coverage.

The remaining simulation and learning parameters are listed in Table III of the paper.
