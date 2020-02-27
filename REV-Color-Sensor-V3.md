**_Specifications_**

* Measurement channels: Red, Green, Blue, Alpha, and Proximity
* Proximity Sensor Range: 1cm - 10cm
* Max. Operating Voltage= 3.3V
* Sensor Type= I^2C
* I^2C Address= 0x52
* Sensor Part= APDS-9151

_**Features**_

* Can detect Color and Proximity
* Built-in (switchable) white LED
* Supports Standard (100kHz) or High Speed (400kHz) I2C

  Color data is best collected within 2cm of the target for
  the strongest color differentiation

DOCS: http://www.revrobotics.com/content/sw/color-sensor-v3/sdk/docs/javadoc/index.html



Java API Notes:
https://github.com/REVrobotics/Color-Sensor-v3-Examples/blob/master/Java/Read%20RGB%20Values/src/main/java/frc/robot/Robot.java
Where example code comes from 

http://www.revrobotics.com/content/sw/color-sensor-v3/sdk/docs/javadoc/com/revrobotics/ColorSensorV3.html
Where the API is stored

* /**
   * A Rev Color Sensor V3 object is constructed with an I2C port as a 
   * parameter. The device will be automatically initialized with default 
   * parameters.
   */
  private final ColorSensorV3 m_colorSensor = new ColorSensorV3(i2cPort);

*   /**
     * The method GetColor() returns a normalized color value from the sensor and can be
     * useful if outputting the color to an RGB LED or similar. To
     * read the raw color, use GetRawColor().
     Color detectedColor = m_colorSensor.getColor();

* /**
   * Note: Any example colors should be calibrated as the user needs, these
   * are here as a basic example.
   */
  private final Color kBlueTarget = ColorMatch.makeColor(0.143, 0.427, 0.429);
  private final Color kGreenTarget = ColorMatch.makeColor(0.197, 0.561, 0.240);
  private final Color kRedTarget = ColorMatch.makeColor(0.561, 0.232, 0.114);
  private final Color kYellowTarget = ColorMatch.makeColor(0.361, 0.524, 0.113);

  @Override
  public void robotInit() {
    m_colorMatcher.addColorMatch(kBlueTarget);
    m_colorMatcher.addColorMatch(kGreenTarget);
    m_colorMatcher.addColorMatch(kRedTarget);
    m_colorMatcher.addColorMatch(kYellowTarget);    
  }


