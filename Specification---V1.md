### Mi Data
1. Data model - Attributes
    * **HP**: 
        - computed from other property in the past one week. 
        - When health goes to zero, Mi go die.
        - This attribute also represents the max health in battle.
    * **CP**: 
        - computed from XP and Level. 
        - Higher CP means higher attack.
    * **Strength**: 
        - computed from human.steps (Goal is calculated from the average step counts of past 7 days.
        - If data is not there (e.g. new iPhone), use the default value of 5000.)
        - Speed should decrease based on time
    * **Stamina**: 
        - computed from distance (Goal is calculated from the average walking+running distance of past 7 days.
        - If data is not there (e.g. new iPhone), use the default value of 2km)
        - Endurance should decrease based on time
    * **Agility**:
        - computed from flights climbed (Goal is calculated from the average flight climbed of past 7 days.
        - If data is not there (e.g. new iPhone), use the default value of 5)
        - Agility should decrease based on time
    * **Mood**: 
        - Min 50 to Max 100
        - computed from interaction 
        - Each petting interaction contributes to 10 points, only 2 petting interaction is allowed every hour
        - Mood will decrease automatically every hour
    * **XP** 
        - each login contributes to 100 exp, value need further discussion
    * **Level** 
        - EXP table

2. How to store and what to store?
    * Realm for iOS local database
    * Exercise start time, end time, current mood

3. Computed properties' formula?

### Mi Name
1. Name generation
2. User input names

### Basic Sprite(Mi) Actions
1. Running
2. Playing
3. Staring Roof

### Status Snapshot
1. Timestamp
2. Mi data
    - Mood

### Exercise
1. What to display in exercise view
    * Human Calories
    * Steps
    * Distance
    * Sports Mode
    * Flights
    * Mi reactions (you run I run)
    * Changes in attribute bars

2. How to handle offline exercise data and its update
    * Store a status snapshot when app goes to background.
    * When use comes back, take the snapshot, calculate base on the time ecllapsed
        - Calculation of mood
        - Process data between last and current checkins
            + data is calculated in the interval of 1 day
            + update HP based on the data for each day
            + calculation for offline data doesn't consider the mood of component in version 1

### Statistic Page (Mi Only, Human refer to Health.app)
1. Show latest data for today in a separate section
2. Show the recent 7 days in charts (only organised by summary of the day for now)
3. Older data are shown in tables (similar to Health.app)
4. Exercise records

### Future work
* Achievements
* Battle
* Mi Items
