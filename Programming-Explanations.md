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
cataLaunch();
```


