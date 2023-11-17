##### What is progs_dump?

progs_dump is a development kit for id software’s Quake. Its purpose is to give mappers more creative options and “quality-of-life” improvements over the original “vanilla” version of the game. The _progs_dump _dev kit has dozens of unique and powerful features that are explained in this manual, in the FGDs and in the included sample maps.

The best way to get an overview of all these features is to load up the start map and play through the [short sample levels](#sample-maps). Only a few of these have monsters and not _every _feature is shown but the majority are.

Your project should be released as a stand-alone mod and installed into its own folder in the Quake directory NOT in the progs_dump folder. 

**The devkit consists of two elements: **

First, there’s the progs_dump “mod” folder. This holds all the sample maps, mapping assets, source code and the documentation you are reading now.

The second element is the _my_mod_ folder inside the _mod_template.zip_ file. This is a streamlined version of _progs_dump _with just the assets you need to make your mod.

**The workflow is simple: **

Use the _progs_dump _mod as a reference and learning tool, then create your own Quake mod with the _my_mod_ folder as a base.

##### Behavior Modifiers {#behavior-modifiers}

Use the following key | values to change health, damage, spawn times, visual effects and more.


<table>
  <tr>
   <td><strong>Key</strong>
   </td>
   <td><strong>Details</strong>
   </td>
  </tr>
  <tr>
   <td>berserk
   </td>
   <td>Skips certain pain animations similar to skill 3 Makes a semi-nightmare monster! e.g. The Enforcer will not stumble after taking damage.
<p>
• 0 Off (Default)
<p>
• 1 Berserk (skip pain animations)
<p>
 \
Excludes Bosses, Zombies and Spawn.
   </td>
  </tr>
  <tr>
   <td>damage_mod
   </td>
   <td>Multiply all damage from this monster by this number (e.g. 4 = Quad damage, 0.5 = half damage)
   </td>
  </tr>
  <tr>
   <td>delay
   </td>
   <td>The <em>delay</em> key allows you to add a custom delay to each trigger spawn. Normally, multiple targets will spawn simultaneously. If you want to stagger the time each monster enters the map, add a delay. 
<p>
Use the drop down menu to select some predefined values or enter a custom value in seconds if you need a specific time set.
   </td>
  </tr>
  <tr>
   <td>drop_item
   </td>
   <td>• 0 (Default) Disabled
<p>
• 1 Drop a Silver Key upon death
<p>
• 2 Drop a Gold Key upon death
<p>
• 3 Drop a Health Vial upon death
<p>
• 4 Drop a Armor Shard upon death
<p>
• 5 Drop one vial and one shard
<p>
• 6 Drop a random combination of 3 vials and/or shards \
 \
Optional:  Use <em>keep_ammo</em> 1 on Grunts, Enforcers or Ogres when this is enabled.
   </td>
  </tr>
  <tr>
   <td>effects
   </td>
   <td>Add a visual effect to an entity
<p>
• 0 None (Default)
<p>
• 1 Brightfield (yellow particles)
<p>
• 4 Bright light
<p>
• 8 Dim light
   </td>
  </tr>
  <tr>
   <td>health
   </td>
   <td>Monsters can have custom <em>health </em>levels.
   </td>
  </tr>
  <tr>
   <td>homing
   </td>
   <td>Enables and acts as a multiplier for homing on non-grenade projectiles. 1 is the maximum (see <a href="#custom-projectile-speed">below</a> for details)
   </td>
  </tr>
  <tr>
   <td>waitmin
   </td>
   <td>When set, homing factor will begin to increase after this many seconds (see <a href="#homing-projectiles">below</a> for details)
   </td>
  </tr>
  <tr>
   <td>infight_mode
   </td>
   <td>See more info 

<p id="gdcalert1" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: undefined internal link (link text: "below"). Did you generate a TOC with blue links? </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert2">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

<a href="#heading=h.5sln79gh6xg6">below</a>
   </td>
  </tr>
  <tr>
   <td>keep_ammo
   </td>
   <td>Stop Ogres, Grunts and Enforcers from dropping backpack ammo by setting to 1. Covered in <a href="https://youtu.be/RnJQc1WldF0">this video</a>.
   </td>
  </tr>
  <tr>
   <td>obit_name
   </td>
   <td>Custom description of WHO killed the player. When used with obit_method, this will set part of the text for a custom obituary.  \
 \
e.g. a Super Soldier! 
   </td>
  </tr>
  <tr>
   <td>obit_method
   </td>
   <td>Custom description of HOW this monster killed the player. When used with obit_name, will set part of the text for a custom obituary. 
<p>
e.g. eviscerated - If empty, defaults to killed.
<p>
Using the examples above, the obituary would read: “Player was eviscerated by a Super Soldier!”
   </td>
  </tr>
  <tr>
   <td>pain_target
   </td>
   <td>see description <a href="#pain_threshold-pain_target">below</a>
   </td>
  </tr>
  <tr>
   <td>pain_threshold
   </td>
   <td>see description  <a href="#pain_threshold-pain_target">below</a>
   </td>
  </tr>
  <tr>
   <td>proj_speed_mod
   </td>
   <td>Multiplier for custom projectile speed (see <a href="#custom-projectile-speed">below</a>)
   </td>
  </tr>
  <tr>
   <td>sight_trigger
   </td>
   <td>Set <em>sight_trigger</em> to 1 to have monsters trigger targets when they see the player. This means they can not trigger an event upon their death. You can still use <em><a href="#pain_threshold-pain_target">pain_targets</a></em>. Covered in <a href="https://youtu.be/RnJQc1WldF0">this video</a>.
   </td>
  </tr>
  <tr>
   <td>spawn_angry
   </td>
   <td>Only when trigger spawned:
<p>
• 0 default behavior - not angry
<p>
• 1 set to 1 to spawn angry at player
   </td>
  </tr>
</table>


  <tr>
   <td>**When using _drop_items_ with keys, take care that the key is accessible by the player when it spawns. Avoid placing monsters near lava or a void where the key could be lost or break the player’s progression in other ways.**

   </td>
  </tr>