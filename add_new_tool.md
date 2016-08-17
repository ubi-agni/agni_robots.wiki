# Adding a new tool

## Overview

* **Wrapping an existing** robot : passing generic properties and instantiating the new tool.
* **Setting up properties** : storing the properties for different instances of the tool
* **Setting up calibration** : storing mounting offsets for different instances of the tool

## Pre-requirements

* The new tool should offer a xacro macro in a separate description package
* The new tool URDF/Xacro should be prefixable, meaning the joint/link/other names should include a prefix variable to permit multiple instances (left/right tools)

## Steps

### Wrapping an existing robot

1. Add the new robot description package to your environment

   Example: adding ```schunk_description```

2. Analyze existing macros and the parameters they require

  * Every required parameters will have to be generated or loaded from properties.
  * If the macro does not contain a joint to attach the tool base to a parent link, this is fine, a single property will be set later. 
  * If the macro already includes a joint to attach the tool base to a parent link, an intermediate _tool_mount_ link must be created because ```agni_description arm_with_tool``` macros explicitly adds a joints to _tool_mount_.

   Example: ```schunk_sdh   with params="parent name *origin"```

  * Here the parameters require a ```parent``` link name, a robot ```name``` and an ```origin```. 
  * The macro includes a joint to parent link, so we create _sdh_mount_ dummy link, and pass this as the parent as well as an zero offset origin. The placement of the hand is done through the calibration file (see calibration)

3. Create a wrapper xacro file agni_description/robots/new_tool_name

   Example: _agni_description/robots/schunk_hand.urdf.xacro_

  Template code, where user properties should be added matching the required properties of the new tool. Note the prefix parameter should always be present and is the only one passed, user properties must be read from props variable as default values.
   ```xml
<?xml version="1.0"?>
<robot name="new_tool_name" xmlns:xacro="http://www.ros.org/wiki/xacro">
  <xacro:include filename="$(find description_package)/path/to/macro/def/of/new_tool.urdf.xacro" />
  <xacro:macro name="tool_wrapper_name" params="property1:=${props.get('property1','default_val1')}
                                          property2:=${props.get('property2','default_val2')}
                                          prefix:=''">

      <!-- instantiate the tool here, using existing macros and passing required property1/parameters --> 

  </xacro:macro>
</robot>
   ```

4. Instantiate the tool within the template macro, using the existing macros of the new description package

Example
```xml
<?xml version="1.0"?>
<robot name="sdh" xmlns:xacro="http://www.ros.org/wiki/xacro">
  <xacro:include filename="$(find schunk_description)/urdf/sdh/sdh.urdf.xacro" />

  <xacro:macro name="schunk_hand" params="prefix:=''">
    <link name="${prefix}sdh_mount" />
    <xacro:call name="schunk_sdh" parent="${prefix}sdh_mount" name="${prefix}sdh" >
      <origin xyz="0 0 0" rpy="0 0 0}"/>
    </xacro:call>

  </xacro:macro>
</robot>

```


### Setting up properties 

Properties in the tool section of _agni_description/robots/robots.yaml_ : 

* **file**: the xacro file of the tool
* **macro**: the macro name to be called
* **mount**:  the name of the tool link that should be attached at the arm mount
* **props**: list of required properties
  * **mass**: total mass of the tool. Helps the robot arm controller to compensate for the additional mass.
  * **cog**: center of gravity of the tool given in the frame of the last robot link ("0.0 0.0 0.0"). Helps the robot arm controller to compensate for the additional mass
  * **user properties** to instantiate the tool, for instance, side, model, tactile_type, port, init_joint_pos, 
* 
in agni_description/robots/robots.yaml