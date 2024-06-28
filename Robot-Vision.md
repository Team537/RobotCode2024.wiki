# Purpose
<p>
This class serves as a manager of cameras, running operations that use
data from multiple cameras to complete tasks.
</p>

# How to use
<p> 
Using <code>RobotVision</code> is incredibly easy. Firstly, you need to create a variable with the <code>RobotVision</code> type and set it equal to a new instance of the RobotVision subclass known as <code>Builder</code>. This will look something similar to the following: 
</p>

```java
RobotVision robotVision = new RobotVision.Builder();
```

<p>
After that, you have to add all the cameras you want this <code>RobotVision</code> object to manage and use to the <code>Builder</code>. This can be done by using either the <code>addLimelightCamera()</code> or <code>addPhotonVisionCamera()</code> methods. This should look similar to the below example: 
</p>

```java
RobotVision robotVision = new RobotVision.Builder()
   .addLimelightCamera(limelight3g)
   .addPhotonVisionCamera(VisionConstants.COLOR_CAMERA_NAME, VisionConstants.COLOR_CAMERA_OFFSET,
            VisionConstants.COLOR_CAMERA_STARTING_PIPELINE);
```

<p>
Finally, call the <code>build()</code> method. This will return a <code>RobotVision</code> object that manages all of the added camera. If you've followed everything as instructed, your code should look something like this:
</p>

```java
RobotVision robotVision = new RobotVision.Builder()
   .addLimelightCamera(limelight3g)
   .addPhotonVisionCamera(VisionConstants.COLOR_CAMERA_NAME, VisionConstants.COLOR_CAMERA_OFFSET,
            VisionConstants.COLOR_CAMERA_STARTING_PIPELINE)
   .build();
```

# Constructors
This class has a private constructor that cannot be accessed by anything other than this class' <code>Builder</code> subclass. Information detailing how to create a <code>RobotVision</code> object can be found in the [How to use](#How-to-use) section.
# Methods
# Properties
# Examples
# Tips and Best Practices
# Dependencies
# Version History
# Author
# References