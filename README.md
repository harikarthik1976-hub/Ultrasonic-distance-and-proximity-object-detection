# Ultrasonic-distance-and-proximity-object-detection
Name : HARI KARTHIK S

Reg No : 212224080017

## Aim 

To measure distance using an HC-SR04 and use a threshold for object 
detection.

## Learning Objectives

• Generate a trigger pulse. 

• Measure echo time. 

• Convert time to distance. 

• Use distance threshold for automation. 

## Required Components / Software 

• Arduino Uno or ESP32 
• HC-SR04 
• LED/buzzer 
• Optional servo barrier 

## Theory 

An ultrasonic sensor measures the time taken for a pulse to travel to an object 
and return. Distance is estimated from time-of-flight and the speed of sound. In an 
ESP32 system, the HC-SR04 ECHO output must be reduced to a safe logic level 
when the module outputs 5 V. 

## Procedure 

1) Connect the sensor.

2) Generate a 10 microsecond trigger pulse.

3) Use pulse In() to measure ECHO.

4) Calculate distance.

5) Set an object threshold such as 20 cm.

6) Move an object toward and away from the sensor and record the
response.

## Program / Logic 

#define TRIG 9
#define ECHO 10
#define LED 8

long duration;
float distance;

void setup()
{
  pinMode(TRIG, OUTPUT);
  pinMode(ECHO, INPUT);
  pinMode(LED, OUTPUT);

  Serial.begin(9600);
  Serial.println("Ultrasonic Object Detection System");
}

void loop()
{
  // Send ultrasonic pulse
  digitalWrite(TRIG, LOW);
  delayMicroseconds(2);

  digitalWrite(TRIG, HIGH);
  delayMicroseconds(10);

  digitalWrite(TRIG, LOW);

  // Read echo duration
  duration = pulseIn(ECHO, HIGH);

  // Calculate distance in cm
  distance = duration * 0.0343 / 2;

  Serial.print("Distance: ");
  Serial.print(distance);
  Serial.print(" cm - ");

  if (distance > 0 && distance < 10)
  {
    digitalWrite(LED, HIGH);
    Serial.println("Object Detected - LED ON");
  }
  else
  {
    digitalWrite(LED, LOW);
    Serial.println("Object Not Detected - LED OFF");
  }

  delay(500);
}


## Expected Output 

Object nearer than the threshold -> LED ON. 
Object farther than threshold -> LED OFF. 

## Output 
<img width="1920" height="1080" alt="Screenshot (141)" src="https://github.com/user-attachments/assets/fdcdd0f7-9890-4f97-8f8e-7a779b291f54" />

## Result 

Distance is measured and the object threshold is used to generate an 
output signal. 

## Viva Questions 

• Why is the travel time divided by two? 

• What factors affect ultrasonic measurement? 

• Why is level shifting important for ESP32 ECHO? 
 
• How can this become a parking sensor? 

## Troubleshooting 

• No reading: check trigger/echo wiring. 

• Random reading: reduce noise and keep sensor perpendicular to 
target. 

• ESP32 reset: verify 5 V ECHO is safely interfaced. 

## Extension Activity 
Replace the LED with a servo barrier or a conveyor diverter. 
