# K-pop-Market-Mapping-and-Audio-Feature-Analysis
**Project Overview**
- **Dataset Scope**: K-pop streaming data (5,000 tracks)
- **Analysis Scope**: Audio feature profiling, lifecycle positioning, and recommendation prototyping
- **Tools**: Jupyter Notebook, Pandas, Seaborn, Matplotlib, SciPy
- **Objective**: To decode the commercial lifecycle and stylistic differences of top-tier K-pop artists using a data-driven approach.

***

### Key Analysis Findings

**1. Audio Feature Segmentation (Boy Groups vs. Girl Groups)**
Statistical validation (Welch's t-test) reveals distinct production strategies:
- **Girl Groups (GG)** dominate the **Danceability & Valence** quadrants (Avg Danceability: 0.748, p=0.0021). Their tracks are optimized for viral social media trends and bright, public-friendly appeal.
- **Boy Groups (BG)** dominate the **Energy** quadrant (Avg Energy: 0.805, p=0.0145). Their tracks rely on intense, high-octane production tailored for core fandom concert experiences.

**2. Artist-Level Sonic Signatures**
- **Stray Kids**: Density distribution confirms a highly concentrated "High-Energy" signature, verifying their "noise music/mala taste" brand identity.
- **NewJeans**: Distribution leans heavily towards "High-Danceability & Mid-Valence", reflecting their signature Y2K chill-pop and R&B groove strategy.

**3. Lifecycle & Market Positioning Map**
By plotting Cumulative Streams against Current Popularity, the market clearly divides into distinct commercial zones:
- **Trending & Peak Momentum**: E.g., ILLIT, Stray Kids' recent releases. High active engagement (Popularity > 85), rapidly accumulating streams.
- **Evergreen / Legacy Catalog**: E.g., BLACKPINK *DDU-DU DDU-DU*. Massive historical streams (> 1B), providing steady long-term passive revenue.
- **All-Time Mega-Hits**: E.g., BTS *Dynamite*, NewJeans *OMG*. Rare tracks maintaining both extreme historical accumulation and ongoing active engagement.

**4. Recommendation Engine Prototype**
- Implemented a Content-Based Filtering mechanism using **Cosine Similarity** across normalized audio features.
- Successfully demonstrated how quantitative audio metrics can be translated into strategic applications like automated playlist generation.

***

### Strategic Implications

- **For A&R / Music Production**: Targeting the "Girl Group" sonic quadrant (high danceability/valence) offers a safer baseline for general public streaming success, whereas the "Boy Group" quadrant requires heavy investment in fandom-building to monetize the high-energy sound.
- **For Catalog Management**: Artists should balance their portfolio between "Trending" promotional pushes and maintaining "Evergreen" hits to ensure a healthy, long-term royalty pipeline.
- ---
Data Analyst: LIU QIONGWEI

Analysis Date: JUNE 4, 2026
