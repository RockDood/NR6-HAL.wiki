# Module Descriptions

## HAL Core  
These two modules are mandatory. HAL is unable to function if these are not present/activated
*  **_HAL Core_**  
This actually gets gears moving. Without it, HAL won't let off the parking brake. There is also a "sleep timer" that delays when HAL starts. Though the variable on the module does nothing. This can still be adjusted by putting `RydHQ_Wait = x;` where `x` is the amount of delay that you want in the `init` field of the module.
*  **_HAL General Settings_**  
This module contains settings to apply to every commander present in the mission. Multiple errors will be triggered if the settings in this module are not declared, either by using the module or by manually declaring them via scripting.

## HAL Commanders  
These modules are used to lay baselines to what a specific commander has available to it. This could be how broad HALs control is with regard to what troops it has available or how it's behaves.
*  **_Ammo Drop Ammo Depot_**  
This is used to designate an ammo depot that will be used for Aerial Ammo Drops. This can be handled two different ways. Either placing ammo crates in the subsequent zone that appears around the module, or by directly syncing what ammo crates you want to be used to the Ammo Depot Module. After the crates are sorted out, just sync to the commander that will be issuing them out.
*  **_Commander Behaviour Settings_**
This module can be used to not necessarily dictate how often certain order types are issued, but the radii for which the waypoints are issued from an objective. If you want waypoints to be more on the objectives you designated, make it closer to 0. If you want your objectives to cover large areas in terms of where fighting could occur, increase these values. This module also includes settings for enabling or disabling some behavioral choices such as fleeing or patrolling.
*  **_Commander Objective Settings_**  
This module deals with how HAL it will go about completing their objectives. Mainly with regards to the actual units that get sent or how it will posture itself for attacking or defending it's designated objectives.
*  **_Commander Personality Settings_**
*  **_Commander Settings_**
*  **_Commander Support Settings_**
*  **_Exclude Squads (Broken)_**
*  **_HAL Commander_**
*  **_Include Squads_**

## HAL Attributes  
*  **_Vehicles RTB Refuel/Rearm/Repair_**

## HAL High Commander (Legacy)  
*  **_High Commander_**
*  **_High Commander Objective_**
*  **_High Commander Settings_**
*  **_High Commander Zone_**

## HAL Objectives  
*  **_Naval Objective (Simple Mode)_**
*  **_Objective (Legacy Mode)_**
*  **_Objective (Simple Mode)_**

## HAL Squad Properties  
*  **_Always Known Enemy_**
*  **_Always Unknown Enemy_**
*  **_Ammo Drop_**
*  **_Assign Close Air Support_**
*  **_Assign Combat Air Patrol_**
*  **_Attack Only_**
*  **_Disable Tasking_**
*  **_First To Fight_**
*  **_Never Request Ammo_**
*  **_Never Request Fuel_**
*  **_Never Request Medic_**
*  **_Never Request Repairs_**
*  **_No Attack Orders_**
*  **_No Defense Orders_**
*  **_No Enemy Contact Reports_**
*  **_No Flanking Orders_**
*  **_No Recon Orders_**
*  **_No Transport Requests_**
*  **_Recon Only_**
*  **_Set as HQ Bodyguard_**
*  **_Set Garrison_**
*  **_Transport Only_**

## HAL Utilities  

*  **_Commander Front_**
*  **_Idle Rally Point_**
*  **_Supports Rally Point_**
*  **_Withdrawal Rally Point_**

## NR6 Tools  

*  **_Asset Compiler_**

## RHQ Modules  
All of these are prefaced with "HAL RHQ". These modules only take what is synchronized with them and adds them to their associated array so that all HAL commanders in the mission are aware of unit/vehicle capabilities. They work off of entity classname. A vehicle/unit only needs to be assigned once regardless of side *unless the vehicle/unit has a different name for the given side.  

This means that a civilian van that gets classified as a Soft Vehicle and an Unarmed Cargo Vehicle only needs to be assigned once if that same exact classname for the vehicle shows up for a guerilla faction.  

*  **_AA Infantry_**  
Placeholder Text
*  **_Aircraft_**  
*  **_All Infantry_**  
*  **_Ammo Supports_**  
*  **_Artillery_**  
*  **_AT Infantry_**  
*  **_Boats_**  
*  **_Cargo Vehicles_**  
*  **_Crewmembers_**  
*  **_Forward Observers_**  
*  **_Fuel Supports_**  
*  **_Ground Attack Aircraft_**  
*  **_Heavy Armor_**  
*  **_Light Armor_**  
*  **_Light AT Armor_**  
*  **_Medical Supports_**  
*  **_Medium Armor_**  
*  **_Recon_**  
*  **_Recon Aircraft_**  
*  **_Repair Supports_**  
*  **_Rocket Artillery_**  
*  **_Snipers_**  
*  **_Soft Vehicles_**  
*  **_Spec Ops (Broken)_**  
*  **_Static AA_**  
*  **_Static AT_**  
*  **_Static Weapons_**  
*  **_Supports_**  
*  **_Unarmed Aircraft_**  
*  **_Unarmed Cargo Vehicles_**  