## 1. Low Fidelity Prototype

In our low fidelity prototype, we combine physical interaction and interface interaction.

![Low Fidelity Prototype of our chair.](https://github.com/Need-more-3-people/Need-more-3-people/blob/main/Image%20for%20Testing%20and%20prototype/low%20chair.png)

In terms of physical interaction, we will use Arduino as our pressure sensor. The Arduino will transmit the data to the web page and perform timing when the user sits down. After sitting for a long time, the user will be reminded by the Arduino in a vibrating way to let the user get up and walk around to reduce the harm caused by sitting for a long time.

![Low fidelity prototype of our website home page](https://github.com/Need-more-3-people/Need-more-3-people/blob/main/Image%20for%20Testing%20and%20prototype/Home%20page%20of%20low%20fidelity%20prototype.png)

![Function of home page](https://github.com/Need-more-3-people/Need-more-3-people/blob/main/Image%20for%20Testing%20and%20prototype/explain%20of%20our%20home%20page's%20function.png)

In the interface, after the user sits in the chair, the time starts to count and is displayed on the left side of the page. The lower-left corner of the page -people around you, as one of the functions, can display the people sitting around the user. When people around the user sit down, their sedentary time will be displayed on the right side of the page. For a user who has been sitting for a long time, the surrounding users can click the poke poke icon to remind him of friendship. After the surrounding users click, the prompt notification will be displayed on the user's avatar. When the Arduino detects that the user is up, the time will stop counting. When the time stops counting, people around cannot click the poke poke function.

## 2. Evaluation 1

### 2.1 Purpose

After completing the low-fidelity prototype, we performed the first evaluation. The purpose of this test is to understand whether the functions covered by the low-fidelity prototype meet the basic needs of users. And through the interview questions to understand more users' expectations and suggestions for improvement, and to lay the foundation for the follow-up medium-fidelity prototype.

> Test method: think aloud and interview
> Interviewees: 3 people
 
### Task:
> 1. sitting in a chair
> 2. Observe your sedentary time
> 3. Check people around
> 4. Check the sedentary time of people around you
> 5. Remind those around you to get up and walk around

### evaluation:
> Task
> 1. sitting in a chair
> User 1: None
> User 2: None
> User 3: None

### 2.2 Observe your sedentary time
>User 1: What should I do if I don't want him to count this time?
>User 2: None
>User 3: Will this time be restarted in the future?

### 2.3 Check people around
>User 1: None
>User 2: None
>User 3: None

### 2.4 Check the sedentary time of people around you
>User 1: None
>User 2: You can arrange this time from largest to smallest. I think someone has just sat down for 10 minutes. There is no need to remind him to get up.
>User 3: It is better to have a filter to filter the time and put the longest sitting time on the top. This way people can keep reminding those who have been sitting for the longest time.

### 2.5 Remind those around you to get up and walk around
>User 1: It's good to have interaction
>User 2: This time filter can be changed
>User 3: Fewer functions

### Interview Question:
>1. Regarding whether our low-fidelity models meet your basic needs for prototypes
>2. How do you feel about the prototype? Do you think it will help you?
>3. Are there any other suggestions for improvement?

#### User1:
>The basic requirements have been met, but I have some questions on the physical equipment side. How do you detect people sitting down?
If someone is sitting incorrectly, for example, if I sit halfway in a chair, what should I do if your Arduino can't detect it?

#### User2:
>Isn’t it weird that you have avatars but no login?
>What should I do if I don’t want others to poke me?
>I think there is a basic page, but it can be more complete, such as creating more pages and adding more functions.

#### User3:
>The basic functions are enough, but this website is quite ordinary, to be honest, and the basic functions are covered but not interesting. Many apps now add some interesting parts, such as building a house or building a community, just to add fun to some persistent apps. You can also think about how to make users stick to it.

### Reflection:
>-Think about how to solve the problem of users with different sitting postures, and think about the problems that Arduino can't detect
>-Add some more functions in the timing part
>-Add login page
>-Solve the situation where users don't want to be poke
>-Consider and enhance the fun of the website

### Improvement
>-Increase the login interface to improve the overall effect of the page

>-You can start the timing by logging in and start timing after the user logs in to the interface, avoiding Arduino's detection errors.

>-Enhance the interest of the webpage, use the earth as an overall healthy environment, and use healthy and dry trees to record user habits.

>-Add multiple button functions under the timer function, so that users can control the situations that they don't want to be poked.

>-Do more functions, consider combining with login. Users who have their own accounts can consider creating historical time records and making a data statistics function.

## 3. Medium Fidelity Prototype

In the Medium fidelity prototype, we refined the pressure sensor function of the seat. We will use tin foil, wood board, and sponge as our pressure sensor. We will make two tin foils and a hollow sponge. We will glue the tin foil to the cardboard and cut off the middle part of the sponge. The two sides of the tin board are connected to the Arduino by alligator clips. When the user sits down, the two sides of the tin board will touch together to achieve a closed circuit. When the user sits down, the time will begin to count.

![Hardware design](https://github.com/Need-more-3-people/Need-more-3-people/blob/main/Image%20for%20Testing%20and%20prototype/Hardware.png)

Compared to the low fidelity prototype, we have added two new pages.

![Log in Page](https://github.com/Need-more-3-people/Need-more-3-people/blob/main/Image%20for%20Testing%20and%20prototype/Log%20in%20page.png)

Considering that some target audiences cannot detect the Arduino due to the random movement of their seats, we made a login page. When the user logs in to the page, the page will start timing. At the same time, the user was authenticated so that the avatar was displayed on the page, which also improved the overall effect of the website.

![New homepage](https://github.com/Need-more-3-people/Need-more-3-people/blob/main/Image%20for%20Testing%20and%20prototype/New%20home%20page.png)

On this page, we made two changes based on the feedback we got. We first arranged "Time" from large to small in order to let users see the people around who should be reminded more clearly. Secondly, we have updated the timing function and added three small functions (Time out, Exit, don't touch me). When the user clicks time out, the time can be paused in order to provide the user with an independent choice. When the user is ready to leave, you can click exit to log out. The Don't touch me function is provided to students who are close to the deadline or who do not want to be disturbed. After they click, poke poke will also turn grey. But unlike exit, although they don't want to be disturbed, they can remind others around.

![User profile](https://github.com/Need-more-3-people/Need-more-3-people/blob/main/Image%20for%20Testing%20and%20prototype/Person%20profile.png)

A new page is added to the prototype, which mainly records the user's data information. Data statistics are performed on the left side of the page to show users a basic personal health condition. The lower-left corner of the page shows the user's sedentary time in a week, and the user's sedentary status can be displayed more intuitively in the form of graphs. The prototype adds an earth model as a sedentary environment for users, and users can use their own exercise time to convert it into sunlight and water to plant trees. The healthier living habits will lead to a healthy state of the earth while being too long will make the earth produce dry trees.

## 4. Evaluation 2

### We use Think Aloud method when we test Students who was studying in UQ Central Library
	
> 1. Use student number to log in to the system.
> User: no problem.
> 2. Find the timer on the website.
> User: it's quite clear.
> 3. Pause your sitting position often.
> User: no problem. If I don't want the time to show so long, should I just pause all the time?
> 4. Check the number of users within 15m around.
> User: The people around me are displayed as circles. I think they can be changed into buildings. If there is a table next to me, the people around me will display the user's avatar on the table next to me.
> 5. Use the poke poke function to remind sedentary students.
> User: Does he have to re-record the time after he gets up and walks around? For example, when he just came back from exercise and sat down, he had to be poke because of his long total time. Maybe we should consider the update time or something.
> 6. Click on your avatar to enter the data page.
> User: no problem.
> 7. Check your daily sitting position often.
> User: Is this sitting time only recorded at school? If I can't record it when I go home, then the result of this statistic is not reliable.
> 8. Assume that you have been sedentary for 2 hours and received reminders from the system/classmates.
> User: If you want to accept reminders from others, do you want to make a prompt window, and then click Accept or something? Visualize the information.
> 9. Return to the main page.
> User: no problem.

### Reflection:
> 1. The total sedentary time will continue to be recorded on the profile page, and the main page will be cleared after the user finishes exercising.
> 2. Reconsider the interface design of people around you.
> 3. Visualize the prompt information: when the user clicks on the prompt, a small window will be displayed to tell whether the user accepts or refuses.
> 4. Rethink special circumstances, such as students who refuse to use the system, or students who don't want to spend too much time and keep clicking pause.


## 5. High Fidelity Prototype

In our final product, we made our project web page using HTML CSS JavaScript programming language. We made Log in the interface, the main interface and the personal profile interface, respectively.

![Login page](https://github.com/Need-more-3-people/Need-more-3-people/blob/main/Image%20for%20Testing%20and%20prototype/Log%20in.png)

First, we will introduce the login interface. This is a very simple interface. Users only need to enter their Blackboard account password, and then they can enter the home page of our UP and Walk. We used a background of the earth and stars. From the colour, we chose green. Because green sometimes represents health, and the purpose of our project is to hope that students studying in school can have healthier study habits.

![Home page](https://github.com/Need-more-3-people/Need-more-3-people/blob/main/Image%20for%20Testing%20and%20prototype/Home%20page.png)

Then comes the home page. We have basically completed the functions proposed by our medium-Fidelity Prototype through HTML JavaScript programming language.
>1. In the upper left corner, we hope that the user can click on the avatar to enter the personal homepage. (The functions of the personal homepage will be described in detail below.)
>2. There is a timer under the personal portrait to time how long the user has been sitting. When they log in to our home page, this timer starts counting. And sync to her or his personal homepage.
>3. Under the timer, we set three buttons, namely, Pause, Exit and Don't touch me. The pause button is easy to understand. When people go out to the toilet or are prompted by the system to exercise, they can click the pause button to pause the timer.
Exit is the key to exit the system. When they leave their seats to finish their studies, the users can choose to quit the system and leave.
The function of pressing the button of Don't touch me is that when people are rushing to do their homework, they don't want to disturb them, but these people still want to remind others when they are slightly relaxed and sit for exercise. Furthermore, when the user presses the button of Don't touch me, the button of their Poke Poke will be greyed out and cannot interact.
>4. "People around you" is our main social function. This map will show the surrounding users who are using this system. If you don't think you poke him hard enough, you can directly "kindly remind" them.
>5. Under the home page, the most important function is "Poke Poke". When users see other people sitting for too long, they can remind them to make their chairs vibrate.

![Personal Profile](https://github.com/Need-more-3-people/Need-more-3-people/blob/main/Image%20for%20Testing%20and%20prototype/Profile%20website.png)

Finally, we designed a personal homepage interface. In this interface, users can see their historical time records and departure records. At the same time, in the histogram below, we designed the mouse suspension display function. When the user places the mouse on the column data, the webpage will show how much time they sat on the day.

For the hardware part, we made a simple display device with Lily Pad and pressure sensor. The pressure sensor is mainly used to detect whether the student is sitting in the seat. When the Value in the pressure sensor exceeds 500, a red light will light up on the Lily Pad, which indicates that the student has already sat in the seat and is ready to start studying.

![Hardware with pressure sensor](https://github.com/Need-more-3-people/Need-more-3-people/blob/main/Image%20for%20Testing%20and%20prototype/Hardware%202.png)

## 6. Evaluation 3

> P1: He can log in quickly with his student account and password. And he thinks the timer on the website is very conspicuous. But for pause, push button, and Don't touch me, the user hopes to do a little more, which will reduce false touches and mistakes. In the function of viewing the surrounding users, they can also find out quickly and try to click on the wafer on the "map". However, due to the heavy and complicated workload, we did not realize this function. Users will also find the Poke poke function very quickly and remind others for a long time.
> When they enter the personal homepage, they can quickly find their historical sedentary records and their daily study time.

>P2:
> 1. Use student ID to log in to the system
> User: can log in normally, hope to provide a way to log in with student card swiping card.
> 2. Discover the timer in the website
> User: I found it easily.
> 3. Pause your sitting time
> User: It can be applied, but I hope to automatically restart the timing when I return to my seat. Because it is easy to turn on the timer.
> 4. Check the number of users within 15 meters
> User: It's easy to apply, I like this design. It might be more interesting if the origin is replaced by the planet of each user.
> 5. Use the poke poke function to remind sedentary students
> User: If many students click poke poke to remind me, will my seat shake? Is the number of clicks online?
> 6. Click on your avatar to enter the data page
> User: Applicable
> 7. Check your daily sitting posture
> User: I think it’s better if there is a daily sports market in the statistics. Or consider sharing data with the health app in the user's mobile phone.
> 8. Assuming that you have been sitting for 2 hours, accept reminders from the system/classmates
> User: Applicable
> 9. Return to the main page
> User: Applicable

### Conclusion: 
> In the final exhibition, we also received many valuable suggestions. First of all, in the future, our system can add student card login, so that users do not need to use web pages to log in, which will be more convenient for them to use.
> Furthermore, we will change the interface about our function bottoms, such as pause, exit, don't touch me. Make them more eye-catching, either by changing their colours or by making their areas bigger.
> Most importantly, we will continue to design how to use it for some disabled people. At the beginning, we paid attention to how to increase functions and how to realize social functions, while ignoring how to make disabled people join our system. They also need healthy living habits.
