# ♾ Design Process Overview

# 1. Conference poster & Promotional Material
**Poster** ![Poster](https://github.com/DECO3500Project/DECO3500_Project/blob/main/image/3-Tradeshow/Tradeshow%20Poster.png)

[Video](https://youtu.be/z_AU-Dssteg?si=0W-s1Vil3uGfOGYu)

# 2. Prototype
  * [Wearable device](https://github.com/DECO3500Project/DECO3500_Project/wiki/Prototype-%E2%80%90-Shall-We-Cook) develop using two Arduino boards with multiple type of sensors.
  * [NFC](https://github.com/DECO3500Project/DECO3500_Project/blob/main/image/3-Tradeshow/Shortcuts.jpg) and [HTML](https://github.com/DECO3500Project/DECO3500_Project/tree/main/Prototype/HTMLs/ShallWeCook) are used to realise "Go get it", combine Kitchen tools with food preference, and the 
  * The [Figma prototype](https://www.figma.com/proto/X5FIVdsP2S1bFrMx241lQ5/DECO3500-Progress-UI---Final-ver?page-id=0%3A1&node-id=2346-28127&node-type=canvas&viewport=275%2C179%2C0.06&t=uFzhnjl240XGxJ4u-1&scaling=contain&content-scaling=fixed&starting-point-node-id=2346%3A28127) was used for most of the other screens on both shared screen projections and [Wrist devices](https://www.figma.com/proto/X5FIVdsP2S1bFrMx241lQ5/DECO3500-Progress-UI---Final-ver?page-id=2001%3A33042&node-id=2001-33126&node-type=canvas&viewport=350%2C179%2C0.1&t=2iDlnNfuYctNtXDj-1&scaling=scale-down&content-scaling=fixed&starting-point-node-id=2001%3A33126)


# 3. Summary
Our design focuses on mutual learning through collaborative cooking among international students in shared accommodation, addressing problems like cultural and language barriers, differing cooking skills, and dietary preferences. Therefore, we designed Shall We Cook, a system designed for international students in shared kitchens. Using shared projection and wrist devices, users engage in real-time, interactive, gamified tasks, fostering social bonds while learning about cultural and family cooking traditions in a relaxed atmosphere.

# 4. Process

## 4.1 Design Proposal (Initial User Research & The initial 2 concept) - W1~6
Initially, we defined the target users as international students who lived in shared accommodations. By conducting [over 20 papers and 4 user interviews](https://drive.google.com/drive/folders/1hFFk7p6zd4gA_ObcQmU9RsUkSoskjztf?usp=sharing), we understand that the kitchen located in an international student-shared accommodation, apartment, and house has limited space and a fixed layout. And also, we identified several common challenges: 
* Cultural and language barriers
* Cooking as a Burden for Novice Cooks
* Differences in Cooking Skills and Dietary Preferences
* Unfamiliarity with different kitchen layouts

To overcome these, mutual learning is highly effective. It promotes collaboration, enhances socialisation, and boosts beginners' confidence and engagement.

Through the paper research, we found that utilizing a Natural User Interface and multimodal input, such as gestures, body movements, voice input, and visual output, can enhance user interactions in cooking. Furthermore, we identified several existing attempts that addressed similar issues but had certain limitations [1-4].

![Existing Attempts](https://github.com/DECO3500Project/DECO3500_Project/blob/main/image/0-Design%20Proposal/Existing%20attempts.png)

Based on these insights, we developed an initial concept where users can watch cooking or food videos, like 'tips' from family or friends back home, on shared screens. They then collaborate to create new dishes, using gamified tasks to exchange tips or stories while cooking. 

![The inital concept](https://github.com/DECO3500Project/DECO3500_Project/blob/main/image/0-Design%20Proposal/The%20initial%20concept.png)

## 4.2 StandUp1 (Further User Research & Develop our Concept) - W7~8

We then conduct further user research to understand the “site”, “people”, and “resources”, including 1 survey, 2 observations, and 5 interviews:
The [Survey](https://docs.google.com/forms/d/1SBKqsKd9rK4L8l7M3JLfoMK-YyV-r8aXwZurWsmLn_k/edit?ts=66d8196f) aimed to provide an overview of target users’ mutual learning experiences during collaborative cooking, covering their demographics, daily cooking habits, collaborative learning experiences, and expectations. We received 38 responses and analyzed the [Insight](https://github.com/DECO3500Project/DECO3500_Project/blob/main/image/1-User%20Research%20Standup/Survey%20Data%20Insights.jpg), highlighting the following key points:
1. Users mainly adopt and prefer interaction forms like talking and body movement
2. The most preferred values among users were: Relaxation, Efficiency & Helpfulness, Fun & Creativity, and Increased 
3. Interaction/Communication. The least preferred value was Competition.

The observation included both [the overall physical environment and common scenarios](https://github.com/DECO3500Project/DECO3500_Project/blob/main/image/1-User%20Research%20Standup/Observation%201%20-%20over%20environment%20%26%20common%20features.jpg), as well as observations of [a complete process](https://github.com/DECO3500Project/DECO3500_Project/blob/main/image/1-User%20Research%20Standup/Observation%202%20-%20whole%20flow.jpg).

![Observation Datas](https://github.com/DECO3500Project/DECO3500_Project/blob/main/image/1-User%20Research%20Standup/Observation-2in1.png)

The [Interviews](https://github.com/DECO3500Project/DECO3500_Project/blob/main/image/1-User%20Research%20Standup/Interview%20Questions.jpg) focused on users' specific experiences in mutual learning for cooking, their needs and problems, and progress and priorities, with [Affinity Diagram](https://github.com/DECO3500Project/DECO3500_Project/blob/main/image/1-User%20Research%20Standup/Affinity%20Diagram.jpg) to gain insights. Based on these findings, we developed a user journey for collaborative cooking, representing the following design opportunities:

![User Journey](https://github.com/DECO3500Project/DECO3500_Project/blob/main/image/1-User%20Research%20Standup/User%20Journey.jpg)

* **Uninitiated Teachers vs. Proactive Students** – Teaching usually occurs only when asked or when mistakes are noticed.
* **Unclear Teaching Instructions, Lack of Detail & Explanation**– This happens due to the focus on cooking activities.
* **Lack of Topics and Consistent Conversation** – (Knowledge, stories, or cooking techniques) – especially between individuals who are not very familiar with each other.
* **Inefficient Preference Communication** – Food preferences and differences matter, but they are sometimes difficult to communicate and integrate into the cooking process, leading to separate cooking.

Additionally, we researched [existing designs for “inspiration”](https://miro.com/app/board/uXjVKo_QMWU=/?moveToWidget=3458764598994880718&cot=14), focusing on collaboration or learning in cooking, as well as international students and shared living. We found that gamification and movement detection are commonly used, encouraging exploration, collaboration, and real-time feedback in the cooking process. 
Based on this research, we designed the first version of [the official concept](https://github.com/DECO3500Project/DECO3500_Project/blob/main/image/1-User%20Research%20Standup/Design%20description.jpg), which provides a relaxed, fun experience that encourages mutual learning in collaborative cooking:
This design visualises collaborative cooking as a progress bar where users earn points and unlock rewards through active participation. Before cooking, users set milestones and preferences for food and chat topics. Points are awarded for completing milestones, and the system tracks progress to encourage teaching and interaction. Users can trigger prompts for help when facing obstacles. Additional points are earned through 4 designed learning methods. Rewards include visual decorations to enhance the dining atmosphere, and the system records the process and generates a collaboration map of user interactions. This storyboard illustrates a typical user scenario:
![Initial Storyboard](https://github.com/DECO3500Project/DECO3500_Project/blob/main/image/1-User%20Research%20Standup/Storyboard.png)


## By StandUp 2 - Paper Prototype Testing, Concept Refine, & Figma Prototype Design 

### Paper Prototype Testing
We conducted [Further research ](https://github.com/DECO3500Project/DECO3500_Project/blob/main/image/2-Functional%20Prototype%20StandUp/Deaktop%20Research.jpg) to refine interaction design mechanisms and tested a paper prototype to evaluate feasibility and user interaction. Our focus was on input methods for task completion, inputs when encountering obstacles, how to propose chat topics, and assessing the effectiveness of the mutual learning mechanism. The [Think aloud](https://github.com/DECO3500Project/DECO3500_Project/blob/main/image/2-Functional%20Prototype%20StandUp/Paper%20prototype%20testing%20plan.jpg) allowed users to complete tasks based on our concept. 
### User feedback includes: 
The shared screen's usage was limited. 
Rarely used hand movement to trigger obstacles, instead asking for help directly.  Consequently, the 4 learning methods which were designed to appear when an obstacle was triggered, are not that effective. 
Food preferences were not used in the following cooking.
### Concept Refine
* **Pre-setting:** Replace the digital shared screen with a portable projector mounted above the cooktop. Based on previous observations, the cooktop is the most frequently used area for cooking and gathering. Voice input will enable users to set cooking milestones, select food preferences, and choose chat topics through the projection.
* **Cooking Progress**: 
  * **Learning Methods**: The hand gesture has been changed to users touching each other's wearable devices. Since users tend to stay close to one another when asking questions, the wrist devices a more accessible for interactions for triggering obstacle notifications. Haptic feedback is provided to ensure notifications are received even when users are not in front of the projection. When encountering a problem, users touch each other’s wrist devices, triggering haptic feedbacks, with a pop-up displaying the four methods. Users can choose one method, and upon completion, the system awards points.
  * **The four learning methods** are:
    * **You Try It**: After the teacher’s demonstration, learners practise by swapping roles with the teacher, detected by wearable device sensors.
    * **Go Get It**: Learners retrieve appropriate tools, with NFC tags confirming correct selections via haptic and visual feedback.
    * **Tell Me Why**: Users share cooking tips and their reasoning, confirmed through voice recognition and wearable devices.
    * **Learn from Stories**: Users narrate the story behind a dish, with task completion confirmed via voice recognition and wearable devices.
  * **Pop-up Chat Topics**: Added haptic feedback and visual notifications to improve their visibility. Prolonged silence will trigger reminders to suggest chatting about pre-set topics.
  * ****Food Preference Notifications****: Users receive reminders of their food preferences during cooking by getting their wrist device close to an item (e.g., chili powder), they get haptic and visual feedback reminders about their preferences (e.g., “People like spicy!”).
3. Reward: After cooking, projection provides visual decorations on the dining table and wall. Users receive a video of the cooking process as a recall. They can view a collaboration network map on the projection screen via a cloud link.
We also created a Figma prototype for the digital prototype.

## By Exhibition - Develop, Final Functional Prototype Testing
### Develop 
Based on the Figma prototype, we tested and analysed functional and mimic parts, and the development methods, including NFC & mobilephone, Arduino, and [Figma](https://www.figma.com/proto/X5FIVdsP2S1bFrMx241lQ5/DECO3500-Progress-UI---Final-ver?page-id=2001%3A33042&node-id=2001-33126&node-type=canvas&viewport=350%2C179%2C0.1&t=2iDlnNfuYctNtXDj-1&scaling=scale-down&content-scaling=fixed&starting-point-node-id=2001%3A33126). We then developed the prototype and projector accordingly. 
Task Flow and Key Features Experienced
In the demonstration, we set a scenario where two users took on the teacher and learner roles. The system captured their voice input and displayed it as text while they set milestones, and food preferences and chat topics were selected through the Figma prototype. Their wearable devices came close together when encountering problems, triggering a vibration notification. They successfully detected NFC tags on kitchen tools with their wearable devices for the 'Go Get It' method. The wearable devices monitored users' positional changes through sensors during the 'You Try It' method. Users experienced the other two learning methods, 'Tell Me Why' and 'Learn from Stories,' and completed all milestones. Rewards were shown through a handmade projector.
### User Experience Evaluation
After the demonstration, observations and questions were posed to evaluate UX and social effects:
   * What do they like or dislike about the design? 
   * How did the product influence their social interactions and whether it facilitates better communication and collaboration? 
   * Whether the interactions embedded in cooking tasks hinder their workflow or improve efficiency? 
### [User Test Result](https://github.com/DECO3500Project/DECO3500_Project/blob/main/image/3-Tradeshow/final%20user%20test%20result%20.png)



# 5. List of Duties
**Yanzhuo Yang**
* Figma Prototype, Visual design
* Desktop Research and UX design

**Tong Pan**
* Development of wrist devices (Arduino part)
* Desktop Research and UX design

**Ji Long**
* HTML development and NFC tag detection
* Video shooting and editing
* Desktop Research and UX design


# 6. Reference

[1]L. Macdonald, “Designing for Location Dependence,” Designforlocation.org, 2024. https://designforlocation.org/

[2]J. Paay, J. Kjeldskov, and M. Skov, “Connecting in the Kitchen: An Empirical Study of Physical Interactions while Cooking Together at Home,” doi: https://doi.org/10.1145/2675133.2675194.
‌
[3]Taichi Isaku and T. Iba, “Creative CoCooking patterns,” Jul. 2015, doi: https://doi.org/10.1145/2855321.2855366.

[4]Noa Morag Yaar et al., “Kitchef: A TUI for Parent-Child Cooking Together,” May 2024, doi: https://doi.org/10.1145/3613905.3650970.

[5]L. Schuhmacher, A. Pagenkopf, Ragavendra Lingamaneni, and J. Scheible, “Emotion Enhancement through Ubiquitous Media Technology in a Smart Kitchen Environment,” Nov. 2018, doi: https://doi.org/10.1145/3282894.3282904.




‌



 