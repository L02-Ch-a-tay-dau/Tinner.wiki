# 🍔 Food Tinder - Discover Cuisine in a New Way

This Major Project (BTL) focuses on solving the daily "What should I eat today?" dilemma through a swipe-based interface and group decision-making features.

---

## 🚀 Core Features

The system integrates 10 key features designed to optimize the food discovery and selection process.

| No. | Feature | Detailed Description | Value Proposition |
|:---:|:---|:---|:---|
| 1 | **Smart Filters** | Filter by radius (Distance), price level ($ - $$$$), cuisine type (Asian, European, Vegan...), and Rating. | Helps users narrow down search results precisely based on real-time needs. |
| 2 | **Restaurant Info Card** | Displays high-quality food images, menu summaries, opening hours, and highlighted reviews. | Provides a quick overview without requiring multiple screen transitions. |
| 3 | **Group "Match" Mode** | Create a room and invite friends to swipe together. When everyone "Likes" a restaurant, it's a Match! | Eliminates indecision and social friction when choosing a place with a group. |
| 4 | **Map & Navigation** | View liked restaurants on a map or navigate directly via Google Maps/Apple Maps with one tap. | Optimizes travel routes and helps visualize proximity. |
| 5 | **AI Recommendation** | Learns from swipe history to prioritize food/restaurants that fit the user's palate (e.g., favoring Sushi if they often like Japanese food). | Personalizes the experience, making discovery faster over time. |
| 6 | **Lucky Spin (Decision Maker)** | A randomizer that selects one restaurant from the user's "Liked" list when they still can't decide. | Adds a gamification element and supports quick decision-making. |
| 7 | **3rd-Party API Integration** | Displays scores and reviews from trusted sources like Google Places, Yelp, or TripAdvisor. | Increases data credibility and provides objective perspectives. |
| 8 | **Call to Action (CTA)** | Direct call button or a simple reservation form sent to the restaurant. | Shortens the funnel from discovery to the actual dining experience. |
| 9 | **"Food Tour" Itinerary** | Suggests a sequential route for an evening (e.g., Main Course -> Dessert -> Bar). | Encourages exploration and adds value for a complete night out. |
| 10 | **Personal Collections** | Save and categorize liked restaurants into custom lists (e.g., "Date Night," "Weekend Hangouts"). | Helps users scientifically manage their personal culinary database. |

---

## 📊 Impact vs. Effort Matrix

The following chart analyzes the prioritization of features based on user impact and development effort.

```mermaid
quadrantChart
    title Impact vs. Effort Matrix
    x-axis "Low Effort (Easy)" --> "High Effort (Hard)"
    y-axis "Low Impact" --> "High Impact"
    quadrant-1 "Strategic Projects"
    quadrant-2 "Quick Wins"
    quadrant-3 "Supportive Features"
    quadrant-4 "Consider Discarding"
    "Info Card": [0.25, 0.92]
    "Smart Filters": [0.25, 0.78]
    "Map Integration": [0.42, 0.75]
    "Personal Collections": [0.48, 0.95]
    "CTA / Booking": [0.32, 0.60]
    "Lucky Spin": [0.38, 0.48]
    "Group Match": [0.75, 0.92]
    "AI Recommendation": [0.92, 0.82]
    "3rd-Party Reviews": [0.72, 0.48]
    "Food Tour": [0.90, 0.62]
```


## 🎯 Product Rationale

Our feature selection is driven by the goal of solving specific user pain points in their daily dining journey.

---

### 1. Focusing on Core Values: Discover & Decide
The heart of the app is supporting two critical actions: **Discovery** and **Decision**. We are not building a static restaurant directory; we are building a tool that helps users find new food and end their indecision quickly.

### 2. "Visual-First" Philosophy
> "People eat with their eyes before they eat with their mouths."

Without vibrant food imagery and transparent information (price, atmosphere, variety), users feel hesitant. Therefore, the **Restaurant Info Card** is prioritized to evoke emotion and build trust from the very first glance.

### 3. Solving the Paradox of Choice
The biggest pain point today isn't "having nothing to eat," but **"having too many choices."**

* Features like the **Lucky Spin** and **Group Match** turn choosing a restaurant from a stressful debate into a fun game (**Gamification**).
* This is our core differentiator, making the app a companion rather than just a lookup tool.

### 4. Retention Strategy
The **Personal Collections** feature acts as the "hook" between the user and the app. When users invest effort into saving their favorite spots, they create a valuable personal database, significantly increasing the **Retention Rate**.

### 5. Elevating Experience with "Food Tours"
The food tour itinerary stimulates curiosity and excitement. We want to turn a standard dinner into a **Micro-adventure**. This increases time spent on the app and provides a unique value proposition that competitors often overlook.