*Rollin’ Fun*

Project Background:   
Skee-Ball Machines are so much fun to use, and they can bring a lot of fun into the household, but not everyone can make it to a fun arcade to do so. Also having friends is something not everyone has either. Like me. But that's ok. Because if you wanted to find a way to connect to strangers, t,friends or even loved ones, or teach your kids math skills, now you can\! Whether it's COVID or a night out with friends, you can now implement this into your home for a more social interaction with friends or even strangers\! Introducing Social Skee Ball where you can answer personal questions and play some good Skee-Ball \!

**Materials Needed: Sparkfun Arduino Kit or Elegoo Arduino Kit. In those kits you need:** 

* About 20+ Male to Female (MTF) pin wires (preferred for LCD display or you can just pin it to the board itself with regular pins. You will have enough to do this with regular pins but probably not enough with MTF pins).  
* Regular (same sides) pin wires.  
* 2 10 k resistors (for the push button and photoresistor)  
* 1 330k resister (options for lcd display)  
* 1 lcd display  
* 1 mini flashlight(if not owned you can use your phone placement and adjust the photoresistor light track for at what light point a point is earned).  
* (optional) 1 sweeper motor (you can use a knob or stepper motor too, between the two stepper is better but the code is different. This will be for retrieving the balls back).   
* 2 small breadboards (or one regular sized but be ready to utilize space)  
* 1 buzzer  
* 1 potentiometer (for the lcd display to make sure it doesn't blow out)  
* 1 or 2 small arduino sparkfun breadboards  
* 1 adapter to plug input code into arduino.  
* 1 usb-c adapter (You need this specific one if you have a Mac computer, if not and you have a USB into your computer, just use that one) to connect to the computer from the arduino.

Experiment: 

For this project I implemented the following code with this diagram for placement for the lcd with the wires. Also before doing any of these steps. plug in your arduino wire that comes with the kit into the Arduino and then into your computer for testing and uploading your code to the arduino.  

**Step 1:** Look at the code and lcd chart (figure to the left) and identify which pins go where. Here is another video for wiring help: ​​[LCD Display and Potentiometer](https://docs.arduino.cc/learn/electronics/lcd-displays/) 

**Step 2:** Take at least 14 MTF wires and either one of your breadboards or one half on your long breadboard and start to pin each pin described in code into the LCD display and follow the chart in unison for what number it goes in. From the video above, decide if you need a 330K resistor, if not, set the pin for the resistor into the power side of the breadboard (the red line and \+ side). You also might also notice that the LCD display when set up correctly might not turn on with words when you upload the code onto it., just letterboxes This is a common problem and should be solved by pressing the RESET button on the arduino board. It should then show your message. 

**Step 3**:  That website above will also teach you to set up the potentiometer, this will control the display brightness on the lcd. Follow that website as well for that next step. You will need more pins, regular or MTF.

**Step 4:** Now with the LCD display pinned, pin the photoresistor. Follow this website to do so: [Photoresistor](https://www.ardumotive.com/how-to-use-a-photoresistor-en.html). You will need 1 10k resistor and 3 wire pins. For this project, the analog pin is indeed in A0. Keep in mind where you pin the photoresistor, this will be the “score maker” in this project and when creating your hardware, you will have to know where it is. 

**Step 5**: Next pin the buzzer. This will go off when you do not complete a level or when you complete the whole game (will play happy birthday). Follow these simple instructions on this website. All you will need are 2 wires to pin each side to the ground and power. Follow this page for more instructions: [Buzzer](https://www.build-electronic-circuits.com/arduino-buzzer/). For this project, the buzzer will be pinned to Pin 12 on the Arduino. 

**Step 6:** The space is getting cozy on the breadboard at this point, but that is ok. Next is the push button. Follow these instructions for the push button: [Push Button](https://docs.arduino.cc/built-in-examples/digital/Button/) You will need 3-4 wires and a 10k resistor to do this. 

**Step 7:**(optional): This is where you can add the motor. The motor’s purpose is to retrieve the balls back so you can keep playing consistently. If you decide to do so, here are two videos for each motor you can use: For coding continuous movement of the sweeper motor, [Sweeper Motor](https://www.youtube.com/watch?v=NV6YHZ2RAqc), [Sweeper moto wiring](https://docs.arduino.cc/learn/electronics/servo-motors/),[Stepper motor](https://docs.arduino.cc/learn/electronics/stepper-motors/). 

For coding for the stepper motor, look at instructions and then copy and paste code for 20 seconds worth. It's a bit messy to use but it is more reliable to me than a sweeper, although a sweeper is simpler. You can use a knob too, but it is way too powerful in my opinion and can be dangerous if not implemented right. You can place the motor pins in whatever space there is left. If you decide not to do so, you can create a decline near where the ball is collected and aim it back to the center of the game to make it more retrievable. 

**Step 8**: (open ended): Your turn to get creative. Take whatever structure you would like for the hardware, and start the mounting process on the game. You can use whatever material you want, but keep in mind these rules in alliance to the game: the photoresistor has to be visible and have a light brighter than the room pointing at it so when the ball passes it, it detects darkness lower than in the code, and rewards a point. WHat that said, a next important step is to make sure that the way you structure the ball going into the goalpost, makes it so that it creates a cycle for the motor to hit, photoresistor to cover, and area to go back to for the user to keep using. You can use as many balls as you want as well. Here is an example of 2 opposite uses of it. One with a cardboard box and one with LEGOS: 

With LEGOS

Step 9: HAVE FUN\! Get flexible with the question if you want a more complicated game\!  

How to Play:

You will be asked 3 questions, one per round. Each round contains answer to that question that you have to then roll in skee-ball fashion, and get that amount of rolls in order to increase your chances of winning. The goal is that you complete all 3 levels to win the whole game. Each round you have 20 seconds to complete the game and you can see you score at the end with what you did. If you win the game, Happy Birthday will play at the end with a final score of 18\. If you lose any round, you will hear a buzzer sound at the end. In order to go to the next question, you have to Press the button each time to move on. Here is a sample of the gameplay. 

Alternatives:

You can use a segment display instead of an LCD board for the visual display of numbers going up. Another good brand of arduino kits is Elegoo arduino kits instead of SparkFun: [Here is the link](https://us.elegoo.com/collections/arduino-kits/products/elegoo-uno-r3-super-starter-kit). You can also use a servo motor or a stepper or knob motor as explained above. There are also many ways to wire different hardware and using the links above, you can explore that if you want more security with power for your project.  Other alternatives are listed within the steps in which the hardware is mentioned. 

Here is a video example of the project: 

Pros of Arduino (SparkFun):

It is simple to utilize if experienced with it previously and can connect to more visually inclined devices than other hardwares. There are also more resources for arduino for more simpler projects, unlike other hardware like Raspberry Pi. Easily accessible on a college campus and can get part rearranged for you if needed more parts, for example, MTF wires. 

Cons of Arduino (SparkFun):

can be more expensive to get more material and can be a hit or miss when using an already used arduino kit from your school for example, because it can be missing stuff or the board can be worn out. If you ever wanted to use this on your own and want to assure all the parts work, but new. They can be pricey: around \$30+ new on [Amazon](https://www.amazon.com/ELEGOO-Project-Tutorial-Controller-Projects/dp/B01D8KOZF4/ref=asc_df_B01D8KOZF4/?tag=hyprod-20&linkCode=df0&hvadid=692875362841&hvpos=&hvnetw=g&hvrand=13670740043540302428&hvpone=&hvptwo=&hvqmt=&hvdev=m&hvdvcmdl=&hvlocint=&hvlocphy=9019667&hvtargid=pla-2281435180218&psc=1&mcid=80a5b47d61dc377992c3c25d65d73272&hvocijid=13670740043540302428-B01D8KOZF4-&hvexpln=73) (here is one)  Difficult to use without a lot of MTF wires so if you can, try getting more of them. for example and can be more hardware heavy with the requirements it needs. 

Conclusion: 

This tutorial used with arduino can be a great implementation to have as a reminder to have fun as well as implement beneficial habits in place of engaging ones. It can be a great way to utilize a more simple build to a project idea like this. Here are some photos of it assembled in a Lego structure\! There are countless ways to implement this project as well as put a twist on  it to cater to computing and solving a problem. It seems unlikely in a game form, but you never know. 

Medium Link: [medium.com/@menib002/rollin-fun-24d11ae9d79b](https://medium.com/@menib002/rollin-fun-24d11ae9d79b)

Video in Google Drive titled: rollinfunTutorial.mov  
And with this all said, here is the code: Feel free to adjust it to your needs. Make sure to change the  if (lightValue \< 40\) { // Assuming \<40 means a ball passed to you adjusted light source/room. 

\#include \<LiquidCrystal.h\>

// LCD setup  
int rs \= 4, en \= 9, d4 \= 7, d5 \= 6, d6 \= 5, d7 \= 8;  
LiquidCrystal lcd(rs, en, d4, d5, d6, d7);

// Pin setup  
int buttonPin \= 11;      // Push button  
int buzzer \= 12;         // Buzzer  
int photoResistor \= A0;  // Photoresistor

// Variables  
int totalScore \= 0;          // Total score across all levels  
int questionIndex \= 0;       // Current question index  
int answers\[3\] \= {4, 6, 8};  // Example answers for the three questions  
String questions\[3\] \= {  
 "What is 2+2?",  
 "What is 3+3?",  
 "What is 4+4?"  
};  
bool allLevelsWon \= true;    // Track if all levels are won

void setup() {  
 // LCD setup  
 lcd.begin(16, 2);  
 lcd.print("Rollin'");  
 lcd.setCursor(1, 3);  
 lcd.print("Fun");  
 delay(4000);  
 lcd.clear();  
 lcd.print("press button");  
        

 // Pins setup  
 pinMode(buttonPin, INPUT);  
 pinMode(buzzer, OUTPUT);

 Serial.begin(9600);  
}

void loop() {  
 // Wait for the button press to start the game  
 if (digitalRead(buttonPin) \== HIGH) {  
   lcd.clear();  
   lcd.print(questions\[questionIndex\]); // Display the question  
   delay(2000);

   int scoreTarget \= answers\[questionIndex\];  
   int score \= 0;

   // Countdown before starting  
   lcd.clear();  
   for (int i \= 3; i \> 0; i--) {  
     lcd.setCursor(0, 0);  
     lcd.print("Starting in...");  
     lcd.setCursor(0, 1);  
     lcd.print(i);  
     delay(1000);  
   }

   lcd.clear();  
   unsigned long startTime \= millis();

   // Game loop (20 seconds max)  
   while (millis() \- startTime \< 20000) {  
     int lightValue \= analogRead(photoResistor);  
     Serial.println("Analog value: " \+ String(lightValue));  
      
     if (lightValue \< 40) { // Assuming \<590 means a ball passed  
       score++;  
       totalScore++; // Update total score  
       lcd.setCursor(0, 1);  
       lcd.print("Score: ");  
       lcd.print(score);  
       delay(500); // Debounce

       // If target score is reached, transition to next question  
       if (score \>= scoreTarget) {  
         lcd.clear();  
         lcd.print("Nice one\!");  
         delay(2000);  
         lcd.clear();  
         lcd.print("Next question\!");  
         delay(2000);  
         lcd.clear();  
         lcd.print("press button");  
         delay(2000);  
         break; // Exit the game loop early  
       }  
     }  
   }

   // If the target was not reached  
   if (score \< scoreTarget) {  
     allLevelsWon \= false; // Mark that the user failed a level  
     digitalWrite(buzzer, HIGH); // Activate buzzer  
     digitalWrite(buzzer,HIGH);  
delay(300);  
digitalWrite(buzzer,LOW);  
delay(200);//wait for 1ms  
digitalWrite(buzzer,HIGH);  
delay(300);  
digitalWrite(buzzer,LOW);  
delay(100);//wait for 1ms  
digitalWrite(buzzer,HIGH);  
delay(300);  
digitalWrite(buzzer,LOW);  
delay(100);//wait for 1ms  
digitalWrite(buzzer,HIGH);  
delay(300);  
digitalWrite(buzzer,LOW);  
delay(100);//wait for 1ms  
digitalWrite(buzzer,HIGH);  
delay(100);  
digitalWrite(buzzer,LOW);  
delay(100);//wait for 1ms  
digitalWrite(buzzer,HIGH);  
delay(300);  
digitalWrite(buzzer,LOW);  
delay(100);//wait for 1ms  
digitalWrite(buzzer,HIGH);  
delay(100);  
digitalWrite(buzzer,LOW);  
delay(100);//wait for 1ms  
digitalWrite(buzzer,HIGH);  
delay(100);  
digitalWrite(buzzer,LOW);  
delay(100);//wait for 1ms  
     digitalWrite(buzzer, LOW); // Deactivate buzzer  
     lcd.clear();  
     lcd.print("You can do");  
     lcd.setCursor(0, 1);  
     lcd.print("better than that\!");  
     delay(2000);  
     lcd.clear();  
     lcd.print("Next question\!");  
     delay(2000);  
     lcd.clear();  
     lcd.print("press button");  
     delay(2000);  
   }

   // Move to the next question  
   questionIndex++;

   if (questionIndex \>= 3) { // After all questions  
     // End of the game  
     lcd.clear();  
     if (allLevelsWon) {  
       lcd.print("Congrats\! You");  
       lcd.setCursor(0, 1);  
       lcd.print("Completed Game\!");  
       playHappyBirthday(); // Play "Happy Birthday" in C Major  
     } else {  
       lcd.print("Better luck");  
       lcd.setCursor(0, 1);  
       lcd.print("next time\!");  
     }

     // Show the total score  
     delay(3000);  
     lcd.clear();  
     lcd.print("Final Score:");  
     lcd.setCursor(0, 1);  
     lcd.print(totalScore);  
     while (true); // Stop further execution  
   }  
 }  
}

void playHappyBirthday() {  
 // Happy Birthday in C Major  
 int melody\[\] \= {262, 262, 294, 262, 349, 330, 262, 262, 294, 262, 392, 349, 262, 262, 523, 440, 349, 330, 294};  
 int noteDurations\[\] \= {  
   8, 8, 4, 4, 4, 2, // Happy Birthday to You  
   8, 8, 4, 4, 4, 2, // Happy Birthday to You  
   8, 8, 4, 4, 4, 4, 4, // Happy Birthday dear \[Name\]  
   8, 8, 4, 4, 4, 2 // Happy Birthday to You  
 };

 for (int i \= 0; i \< 25; i++) {  
   int duration \= 1000 / noteDurations\[i\]; // Calculate note duration  
   tone(buzzer, melody\[i\], duration);  
   delay(duration \* 1.30); // Add a slight gap between notes  
   noTone(buzzer);  
 }  
}

