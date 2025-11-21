# **Cooperative AI Diet & Fitness Planner**

This is a **Task Cooperative Agent System** designed to create personalized diet and workout plans. It uses a multi-agent architecture where a "Nutritionist Agent" calculates biological requirements and a "Planner Agent" optimizes the schedule.

## **Key Features**

* **Cooperative Agents:** Two specialized agents working together to solve the user's goal.  
* **Machine Learning Integration:** Uses Linear Regression (scikit-learn) to predict the estimated time to achieve the target weight based on historical data.  
* **Indian Context:** Specialized recipe database with vegetarian and non-vegetarian Indian meals.  
* **Feasibility Checks:** Ensures macro targets (Protein/Carbs/Fat) are physiologically realistic.

## **Files in this Repository**

1. diet\_agent\_interactive.py: The main Python application code.  
2. goals\_dataset.csv: The dataset used to train the ML time estimation model.  
3. requirements.txt: List of required Python libraries.

## **How to Run in the Lab**

1. Install Dependencies:  
   Open your terminal or command prompt and run:  
   pip install \-r requirements.txt

2. **Run the Agent:**  
   python diet\_agent\_interactive.py

3. Interact:  
   Follow the on-screen prompts to enter your Age, Weight, Height, and Goal.

## **Agent Workflow**

1. **Input:** User provides biometrics and goal (e.g., Muscle Gain).  
2. **Nutritionist Agent:** \- Calculates BMI and TDEE (Mifflin-St Jeor Equation).  
   * Trains/Uses Linear Regression on goals\_dataset.csv to predict timeline.  
   * Sets feasible macro targets (e.g., 2.2g Protein/kg for muscle gain).  
3. **Planner Agent:**  
   * Selects meals from RECIPE\_DB to match the targets.  
   * Assigns a workout plan from WORKOUT\_PLANS.  
4. **Output:** Displays a 7-day plan and an alignment graph.