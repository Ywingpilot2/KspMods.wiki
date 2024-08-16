# Introduction
This page has a list of starting samples, which can help gain an understanding of how to use the language.

# Hello World!
The hello world script, this is typically peoples first script.
```
import computing
import kerbnet

log("hello world!")
log(concat("the time is: {0}", time))
```

# Death Burn
This script will set the throttle to 0.5 if within 500 meters of the ground and falling at 40m/s, or if its within 150 meters of the ground it will burn at full throttle.
```
import computing
import vessel

if (VESSEL.ground_dist <= 150.0 && VESSEL.vertical_speed <= -40 || VESSEL.horizontal_speed <= -40)
{
	display("burn has started!")
	VESSEL.throttle = 1
}
elif (VESSEL.ground_dist <= 500.0 && VESSEL.vertical_speed <= -40 || VESSEL.horizontal_speed <= -40)
{
	display("light burn has started!")
	VESSEL.throttle = 0.5
}
else
{
	display("not burning yet")
}
```

# Solar Panel Extender
This script extends all solar panels on a vessel
```
import computing
import vessel

foreach (Part part in VESSEL.get_parts())
{
	if (!part.has_module("Deployable Solar Panel"))
		continue
	part.activate_action("Extend Solar Panel")
}
```

# Auto-Lander
This script is capable of fully autonomous landings on various celestial bodies, from the Mun to Duna it is capable of safely landing any lander of any size.
```
import computing
import kerbnet
import vessel
import system.numerics

// fuck everything
func void emergency_measures()
{
	if (!VESSEL.sas.can_sas(sas_mode.radialout))
		throw "VESSEL IS ABOUT TO CRASH!"
	
	VESSEL.sas.set_sas(sas_mode.radialout)
	VESSEL.throttle = 1
}

// only slight adjustment needed
func void gentle_burn()
{
	VESSEL.sas.set_sas(sas_mode.retrograde)
	VESSEL.throttle = 0.25
}

// gently control descent 
func void cruise_control()
{
	VESSEL.sas.set_sas(sas_mode.retrograde)
	VESSEL.throttle = 0.5
}

// burn through large swaths of velocity with Retrograde sas and full throttle
func void controlled_burn()
{
	VESSEL.sas.set_sas(sas_mode.retrograde)
	VESSEL.throttle = 1
}

// gets the amount of delta v burned per second
func float get_dv_sec()
{
	float deltav = VESSEL.stage_manager.get_deltav()
	double time = VESSEL.stage_manager.get_burntime()
	return deltav / time
}

func double GetSpeed()
{
	return abs(VESSEL.vertical_speed) + abs(VESSEL.horizontal_speed)
}

// gets how long until we hit the ground
func double get_land_time()
{
	return VESSEL.ground_dist / GetSpeed()
}

// gets how far we are travelling per second
func double get_speed_sec()
{
	return GetSpeed() * 2 / get_land_time()
}

// gets the difference between 1/10th of the velocity per sec and accel per sec
func double get_offset()
{
	float vsec = get_dv_sec() / 2
	double asec = get_speed_sec()
	double offset = asec - vsec
	log(to_string(offset))
	return offset
}

// whether we should start burning based on this speed and height
func bool speed_check()
{	
	float vsec = get_dv_sec()
	double asec = get_speed_sec()
	
	return asec > vsec / 2
}

// Gets the speed rank
// -1 - no burn needed currently atm
// 0 - gentle_burn
// 1 - cruise_control
// 2 - controlled_burn
func int get_speed_rank(double offset)
{
	if (offset <= 3)
		return -1
	
	if (offset <= 6)
		return 0
	
	if (offset <= 15)
		return 1
	
	return 2
}

// stop burning and rotate the craft towards the ground, we are here.
func void landing()
{
	VESSEL.sas.set_sas(sas_mode.radialout)
	
	double offset = get_offset() * 2
	int rank = get_speed_rank(offset)
	
	if (rank == -1)
		VESSEL.throttle = 0
	if (rank == 0)
		VESSEL.throttle = 0.15
	if (rank == 1)
		VESSEL.throttle = 0.25
	if (rank == 2)
		VESSEL.throttle = 0.5
}

// we need to either do emergency operations or kill boosters to allow for landing
if (VESSEL.ground_dist <= 10)
{
	if (GetSpeed() >= 10)
	{
		emergency_measures()
		display("emergency_measures active")
		return
	}
	
	display("landing active")
	landing()
	return
}

if (get_land_time() <= 150 && VESSEL.vertical_speed <= 0)
{
	display("descent operation active")
	
	if (speed_check())
	{
		int rank = get_speed_rank(get_offset())
		
		switch (rank)
		{
			case -1
			{
				return
			}
			case 0
			{
				gentle_burn()
				display("gentle_burn active")
				break
			}
			case 1
			{
				cruise_control()
				display("cruise_control active")
				break
			}
			case 2
			{
				controlled_burn()
				display("controlled_burn active")
				break
			}
		}
	}
	
	return
}

if (GetSpeed() >= 0)
{
	VESSEL.sas.set_sas(sas_mode.radialout)
}

display("maintaining course")
```