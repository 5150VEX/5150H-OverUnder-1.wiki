# Vars

### bool wingOn

**Initialization:**
``` c++
// [line 83] main.cpp
bool wingOn = false;
```
**Found in:**
``` c++
// none
```

# Voids

This is an extensive list of all the functions used in the bot's code. This list will not go over LemLib voids or PROS

### void cataLaunch()

**Function:**
``` c++
// [line 101] main.cpp
void cataLaunch(){
	if(controller.get_digital(pros::E_CONTROLLER_DIGITAL_R2)){
		cata.move(-100);
		//cout("cata is running");
	} else {
		cata.brake();
	}
};
```

**Found in:**
``` c++
// [line 186] main.cpp > void opcontrol()
void opcontrol() {...
    cataLaunch();
...};
```


