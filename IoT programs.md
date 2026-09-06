
### First program - LEDs blinking

```cpp
int leds[] = {11, A2, A3, A4, A5}; // Assign pins for the LEDs
int numLEDs = 5;
int delayTime = 1000; // Delay between LED changes in milliseconds
int direction = 1; // 1 for forward, -1 for backward
int currentLED = 0;

void setup() {
  for (int i = 0; i < numLEDs; i++) {
    pinMode(leds[i], OUTPUT);
  }
}

void loop() {
  // Turn off all LEDs
  for (int i = 0; i < numLEDs; i++) {
    digitalWrite(leds[i], LOW);
  }

  // Turn on the current LED
  digitalWrite(leds[currentLED], HIGH);
  delay(delayTime);

  // Update the current LED index, reversing direction if needed
  currentLED += direction;

  if (currentLED >= numLEDs - 1 || currentLED <= 0) {
    direction *= -1; // Reverse direction
  }

  // if (direction = 1)
  //   digitalWrite(numLEDs, LOW);
}
```

### Second program - Buzzer

```cpp
// Define pin
// RM17 - RM9 connected

int buzzer_pin = 9; // Arduino pin #23/D9 or Board pin P38

void setup() {
  pinMode(buzzer_pin, OUTPUT);
  Serial.begin(9600);

  digitalWrite(buzzer_pin, HIGH);
}

void loop() {
  digitalWrite(buzzer_pin, LOW);
  Serial.print("relay OFF");
  delay(1000);

  digitalWrite(buzzer_pin, HIGH);
  Serial.print("relay ON");
  delay(1000);

  // digitalWrite(buzzer_pin, LOW);
  return;
}
```

### 3rd program - ultrasonic sensor

```cpp
const int trigPin = 6;   // Trig Arduino pin 21/D7 or Board pin 37
const int echoPin = 7;   // Echo Arduino pin 20/D6 or Board pin 35

// Defines variables
long duration;
int distance;

void setup() {
  pinMode(trigPin, OUTPUT); // Sets the trigPin as an Output
  pinMode(echoPin, INPUT);  // Sets the echoPin as an Input

  Serial.begin(9600); // Starts the serial communication
}

void loop() {
  // Clears the trigPin
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);

  // Sets the trigPin on HIGH state for 10 microseconds
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  // Reads the echoPin and returns the sound wave travel time
  // in microseconds
  duration = pulseIn(echoPin, HIGH);

  // Calculating the distance
  distance = duration * 0.034 / 2;

  // Prints the distance on the Serial Monitor
  Serial.print("Distance: ");
  Serial.println(distance);

  delay(2000);
}
```

### 4th program

```cpp
// Define pin
// Make the connection
// RM17 - RM9 connected

int Relay_pin = 8; // Arduino pin #23/D9 or Board pin P38

void setup() {
  pinMode(Relay_pin, OUTPUT);  // Declare relay pin as OUTPUT
  Serial.begin(9600);          // Start the Serial communication

  digitalWrite(Relay_pin, HIGH); // Make the output HIGH
}

void loop() {
  digitalWrite(Relay_pin, LOW);  // Make the pin LOW
  delay(1000);                    // Delay of 1 second

  digitalWrite(Relay_pin, HIGH); // Make the pin HIGH
  delay(1000);                    // Delay of 1 second and continue in the loop
}
```

### 5th program

```cpp
// Connect RM3 to RM20

int res = 0; // Declaring the variable that will store the value of photoresistor
int sensor = A0; // Assigning Arduino pin for photoresistor
int led = A2; // Assigning Arduino pin for LED

void setup() {
  Serial.begin(9600); // Setting the baud rate for serial communication
  pinMode(A2, OUTPUT); // Assigning mode to LED pin
}

void loop() {
  res = analogRead(sensor); // Getting the value of photoresistor
  Serial.println(res); // Displaying the photoresistor value on serial monitor

  if(res > 100) {
    // When the value of sensor is less than 100
    Serial.println("Low intensity"); // Displaying low intensity
    digitalWrite(A2, LOW); // Keep the LED off
  }
  else {
    // Otherwise turn the light on
    Serial.println("High Intensity"); // Displaying high intensity
    digitalWrite(A2, HIGH); // Turn the LED on
  }

  delay(1000); // Delay of 1 second
}
```

### 6th program

```cpp
// Define pin
// RM6 - RM23 connected

int soil_pin = 1; // Arduino pin #9/A1 or Board pin P11

void setup() {
  pinMode(soil_pin, INPUT); // Declare soil sensor pin as INPUT
  Serial.begin(9600); // Start the Serial communication
}

void loop() {
  int moisture_value = analogRead(soil_pin); // Read the soil moisture value

  Serial.print("Soil Moisture value : "); // Display the soil moisture value
  Serial.println(moisture_value); // Display the moisture value

  // Checks if it has reached the threshold value

  delay(1000); // Delay of 1 second
}
```

