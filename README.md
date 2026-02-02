# Overview

## Comparing Preferences vs. Reality: Spotify Music Analysis

This project explores the relationship between what listeners say they like and the audio features of songs that are actually popular on Spotify. Using both survey data and large-scale Spotify track data, I analyzed how musical attributes like energy, tempo, valence, and vocal presence influence popularity and whether that aligns with user preferences. 

## Project Goal

The goal of this project was to answer:

  1. Do listener preferences match the audio features of songs that become popular on Spotify?

I compared:

  1. Self-reported listener preferences (genres, listening habits, time of day)

  2. Measured Spotify audio features (energy, tempo, valence, loudness, instrumentalness, speechiness, popularity)

  to see if people’s stated tastes reflect what actually charts. 

## Data Sources

Spotify User Survey Dataset:

  - Provided listener preferences, demographics, and listening habits

  - Used to understand what people believe they enjoy in music

Spotify Tracks Dataset (Kaggle):

  - 114,000 songs

  - Included 21 audio attributes from Spotify’s API (energy, tempo, valence, loudness, popularity, etc.)

  - Used to analyze what characteristics popular songs actually have 

## Visualizations & Analysis
###  Grouped Bar Chart (Survey Data)

  - Compared favorite genres across age groups

  - Found that melodic genres were preferred across most age ranges

  - Younger groups showed unexpected interest in classical music

  - Addressed readability issues by adjusting chart layout based on feedback 

### Pie Chart (Survey Data)

  - Showed when people listen to music most

  - Nighttime (6pm–1am) dominated with 60% of responses

  - Morning listening was lowest

  - Improved clarity by removing unnecessary decimal precision 

### Binned Bar Chart (Track Attributes)

  - Analyzed song energy vs. popularity

  - Most popular songs cluster in medium energy ranges

  - Very low and very high energy songs tend to be less popular

  - Introduced the idea of an “energy sweet spot” 

### Density Scatter Plot (Track Attributes)

  - Compared instrumentalness and speechiness vs. popularity

  - Switched from a normal scatter plot to a density scatter plot due to dataset size

  - Found that popular songs:

    - Are not highly instrumental

    - Are not heavily spoken/rap

    - Tend to have melodic vocals

  - Reinforced the “balanced middle” pattern 

### Bubble (Circle) Plot

  - Explored tempo, valence (mood), loudness, and popularity

  - Popular songs cluster around:

    - Mid tempo (100–150 BPM)

    - Medium valence (not too happy/sad)

  - Loudness showed less impact on popularity

  - Further supported the “musical sweet spot” concept 

### Dashboard

I combined all visualizations into a dashboard comparing:

What Listeners Say vs What Data Shows:
  - Prefer melodic genres	Popular songs sit in mid energy ranges
  - Listen mostly at night	Popular songs favor balanced vocals
  - Expect high-energy hits	Hits actually avoid extreme attributes

This highlighted a key contradiction:
  - People think they like extremes, but popular music lives in the middle. 

## Key Findings

Popular songs consistently fall into moderate ranges of:

  - Energy

  - Tempo

  - Mood (valence)

Songs with clear melodic vocals outperform highly instrumental or speech-heavy tracks

Extreme musical attributes don’t perform as well as balanced ones

There is a gap between perceived preferences and what actually becomes popular

**Conclusion**: Spotify hits tend to succeed not because they are extreme, but because they strike a balanced “sweet spot” across multiple audio features.
