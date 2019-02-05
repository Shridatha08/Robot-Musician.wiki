# Table 1:  Information Collected by various sources 
  |Sl.no|Components/parts used |Mechanism /principle identified|Links|
  |-----|----------------------|-------------------------------|-----| 
  ||Electronics/Mechanical||| 
  |1|Arduino mega | Arduino is an open source microcontroller which can be programmed , erased and reprogrammed at any instant of time.It can interact with sensors and actuators based on simple microcontroller boards.|www.forum.arduino.cc| 
  |2| DC motor|A motor is an electrical machine which converts electrical energy into mechanical energy Chassis: The outer structural framework of a piece of audio, radio, or computer equipment |https://www.electronics-tutorials.ws/io/io_7.html| 
  |3| Servo motor| A servo motor is a rotary actuator or linear actuator that allows for prcise control of angular or linear position, velocity and acceleration. It consists oof a suitable motor coupled to a sensor for positon feedback.|https://www.freetronics.com.au/products/sub-micro-servo-motor| 
  |4| Stepper motors| This is a type of motors with a special arrangement of coils that allows you to turn a fraction of a degree by sending a pulses to the motor.|https://www.freetronics.com.au/blogs/news/8356831-introduction-to-stepper-motors|
|5|Stepper motor driver ULN2003| ULN2003 IC is one of the most commonly used Motor driver IC. This IC comes in handy when we need to drive high current loads using digital logic circuits like Op-maps, Timers, Gates, Arduino, PIC, ARM etc.|https://www.theengineeringprojects.com/2017/06/introduction-to-uln2003.html |
  |6| Circuit Board|The working principle of the circuit board is: the base plate insulating material is separated from the conductive copper foil surface layer.|https://www.techopedia.com/definition/6478/circuit-board | 


### Youtube videos  
   1. https://www.youtube.com/watch?v=rwh_acqT6J0 ( Robots Playing Instruments Videos)  
 Using the vs1053 codec chip it has a MIDI player built into it (and can play most any audio file- MP3, AAC, Ogg Vorbis, WMA, MIDI, FLAC, WAV. it can also record). Just send serial data to it, and it outputs stereo audio. 

   2. https://www.youtube.com/watch?v=z5ofDFLyTWQ (M2M Challenge: Arduino Musical Robots)  
    Georgia Tech’s Robotic Musicians and Musical Cyborgs features Shimon, the robotic marimba player, alongside other robotic musicians and a drummer who wears an assistive robotic drumming prosthesis. Shimon utilizes artificial intelligence and creativity algorithms that push musical experiences and outcomes to uncharted domains.
  
  3. https://www.youtube.com/watch?v=DBqdnujBSpI (Robot Guitar - Arduino )  
     The device is a robot that can play a fully automated acustic guitar. 
The commands are transmitted by an android smartphone,that by the means of a terminal Bluetooth send the code to Arduino, this code corresponds to the song to perform. Arduino decodes the received code and processes the program corresponding to one of the tasks stored in memory, providing the actuators (motor steppers and servomotors) the necessary instructions for the correct function of the robot. The guitar is placed horizontally on a smooth and regular surface where all the handcrafted supports are to support the various actuators. 

   4. https://www.youtube.com/watch?v=derm_641ILo (Robot drummer controlled by Ableton Arduino with MAX) 
      This is a robot which plays drum according to the command given by arduino mega.It uses mechanical components such as stepper motors, gears, arm.

  5. https://www.youtube.com/watch?v=Ttm62RBdOuo (Coke piano launchpad)
     This is coke piano/launchpad. Built using an arduino mega and a python script, with the PyAudio library. Basically, the launchpad can play any sound loop in .wav, so I added some samples and some piano sounds.
The hardware (the protoboard with the arduino and components) is made of lots of transistors for 'body signal' amplification, so the coke I touched activates the transistor (BC548B NPN). The cokes are plugged in directly to the transistor's base with an wire. Then the arduino reads the data and sends it via serial to the python script. 