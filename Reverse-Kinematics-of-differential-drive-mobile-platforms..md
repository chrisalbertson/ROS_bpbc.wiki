You can search around of the web for this and so many have it wrong or they are using Gazebo simulation.   The information below is from a very helpfullRedit post.   I've copied it here.  (Credit to "Robz" on Redit.)
answered Jul 31 '13 at 9:52

Find the turning radius, calculate the center point of the arc, and then calculate the robot's next point. 
The turning radius would be infinite if the robot is moving straight, but in the straight case, the math is simple.
![](images/diffDriveKinematic.png)

Here is some sample code

```C++
// leftDelta and rightDelta = distance that the left and right wheel have moved along
//  the ground

if (fabs(leftDelta - rightDelta) < 1.0e-6) { // basically going straight
    new_x = x + leftDelta * cos(heading);
    new_y = y + rightDelta * sin(heading);
    new_heading = heading;
} else {
    float R = unitsAxisWidth * (leftDelta + rightDelta) / (2 * (rightDelta - leftDelta)),
          wd = (rightDelta - leftDelta) / unitsAxisWidth;

    new_x = x + R * sin(wd + heading) - R * sin(heading);
    new_y = y - R * cos(wd + heading) + R * cos(heading);
    new_heading = boundAngle(heading + wd);
}
```
