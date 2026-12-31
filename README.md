<p align="center"><picture>
  <source media="(max-width: 640px)" srcset="images/header-phone.svg">
  <img src="images/header.svg" alt="Raaidah Ahmad. Building and evaluating data-driven systems. Data Science, Machine Learning, Software. A chart of model performance under sensor drift shows the rolling false positive rate rising after drift is detected and falling to zero once the model is retrained." width="100%">
</picture></p>

I’m a Data Scientist based in Lagos, Nigeria. My work spans data analysis, machine learning and software development.

I like working through problems from the data itself: understanding what is happening, exploring possible explanations, developing a solution and evaluating the outcome.

I’m particularly interested in model behaviour, especially how performance changes when data distributions shift, where models make mistakes and whether an intervention actually improves the result.

<p align="center">
  <a href="#user-content-machine-learning">Machine Learning</a> &nbsp;·&nbsp;
  <a href="#user-content-software-engineering">Software Engineering</a> &nbsp;·&nbsp;
  <a href="#user-content-approach">Approach</a> &nbsp;·&nbsp;
  <a href="#user-content-technical-stack">Technical Stack</a> &nbsp;·&nbsp;
  <a href="#user-content-about-me">About</a>
</p>

## Machine Learning

### [Anomaly Detection Service](https://github.com/raaidahahmad/model-to-production-anomaly-detection)

#### The problem

A model can perform well during training and still struggle when the environment it operates in changes.

I explored this through a simulated industrial anomaly detection problem involving sensor drift. As sensor temperatures shift, normal operating conditions can begin to look like faults to a model trained on earlier data.

The experiment focused on whether retraining could help the model adapt, and what that adaptation would mean for its ability to detect actual faults.

<p><picture>
  <source media="(max-width: 640px) and (prefers-color-scheme: dark)" srcset="images/anomaly-phone-dark.svg">
  <source media="(max-width: 640px)" srcset="images/anomaly-phone-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="images/anomaly-dark.svg">
  <img src="images/anomaly-light.svg" alt="Retraining eliminated false alarms but reduced fault detection. Before retraining, 34.9% of good parts were incorrectly flagged and 99% of real faults were detected. After retraining, 0.0% of good parts were incorrectly flagged and 61% of real faults were detected." width="100%">
</picture></p>

#### Results and evaluation

With sensor temperatures shifted by 5&nbsp;°C, the original model detected 99% of real faults. However, it also incorrectly classified 34.9% of good parts as faulty.

I retrained the model to account for the shift. The false positive rate dropped to 0%, but fault detection fell to 61%.

That was the interesting part of the experiment.

The retrained model was much less likely to raise unnecessary alarms, but it also missed more actual faults. Optimising one aspect of performance had come at the expense of another.

In an industrial setting, those two errors have different consequences. Unnecessary alarms can disrupt operations, while missed faults can have much more serious implications. The results make a case for evaluating models against the actual costs of their predictions, rather than treating a better individual metric as an overall improvement.

- **Technology:** Python, scikit-learn, FastAPI, SQLite, MLflow, Streamlit, Docker and GitHub Actions.
- **Implementation:** One command starts the API service, monitoring components and dashboard.
- **Explore:** [Source code](https://github.com/raaidahahmad/model-to-production-anomaly-detection) · [System architecture](https://github.com/raaidahahmad/model-to-production-anomaly-detection/blob/main/docs/architecture.png) · [Dashboard](https://github.com/raaidahahmad/model-to-production-anomaly-detection/blob/main/docs/dashboard.png)

<sub>The factory environment and sensor data are simulated.</sub>

## Software Engineering

### [Habit Tracker](https://github.com/raaidahahmad/oofpp-habit-tracker)

#### The problem

Tracking habits is relatively simple. Maintaining accurate streaks across different schedules is a little more involved.

A daily habit and a weekly habit have different completion requirements. Missed activities, date handling and consecutive completion periods all need to be accounted for when calculating streaks.

I built a command-line habit tracker to implement these behaviours, with persistent storage and automated tests.

<p><picture>
  <source media="(max-width: 640px) and (prefers-color-scheme: dark)" srcset="images/habits-phone-dark.svg">
  <source media="(max-width: 640px)" srcset="images/habits-phone-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="images/habits-dark.svg">
  <img src="images/habits-light.svg" alt="Tracking consistency across daily and weekly habits. Longest streak in four weeks of sample application data: drink water 28 days, read for 20 minutes 28 days, exercise 14 days, weekly grocery shop 4 weeks, clean the apartment 4 weeks." width="100%">
</picture></p>

#### Implementation

The application supports creating, editing and completing habits, with records stored in SQLite so that progress is retained between sessions.

It handles both daily and weekly habits and calculates the longest streak for individual habits or across the entire collection.

I also implemented automated tests to check the application’s operations and verify that streak calculations behave as expected.

- **Technology:** Python and SQLite. No third-party dependencies.
- **Testing:** 32 automated tests.
- **Explore:** [Source code](https://github.com/raaidahahmad/oofpp-habit-tracker)

## Approach

### How I approach technical problems

1. Understand the problem
2. Establish a baseline
3. Evaluate beyond headline metrics
4. Investigate failure cases
5. Make the work reproducible

## Technical Stack

| Area | Technologies |
| :-- | :-- |
| Programming and data | Python, SQL, pandas, NumPy, SciPy |
| Machine learning | scikit-learn |
| APIs and backend | FastAPI |
| Data storage | SQLite |
| Experiment tracking | MLflow |
| Visualisation and dashboards | Streamlit |
| Deployment and environments | Docker |
| Testing and automation | pytest, unittest, GitHub Actions |

## About me

I’m interested in understanding patterns in data, particularly when those patterns can help explain decisions and behaviour.

One area I find especially interesting is customer retention. Why do some customers continue using a product while others disengage? What changes between those experiences, and how much of that behaviour can we understand from the data?

Questions like these are part of what draws me to data science. There’s usually more to investigate than what appears in the initial dataset or dashboard.

Outside individual projects, I’m interested in the broader intersection of machine learning, software engineering and the development of data-driven products.

### Experience

Data Science Intern, FlipRobo Technologies · December 2021 – June 2022.

<p>
  <a href="https://raaidahahmad.com"><img src="images/button-website.svg" alt="Personal Website" height="42"></a>
  <a href="https://www.linkedin.com/in/raaidah-ahmad"><img src="images/button-linkedin.svg" alt="LinkedIn" height="42"></a>
</p>
