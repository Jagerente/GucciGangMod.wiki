# GucciGangMod
![Art by Bishop](https://i.imgur.com/72NvqqP.png)
> [Latest version is v5.8.20](https://github.com/Jagerente/GucciGangMod/releases)
## Features
### Loading Screen
![Loading Screen](https://i.imgur.com/cSj3prp.png)
* **Added Loading Screen.**

### Main Menu
![Main Menu](https://i.imgur.com/YuoqefV.png)
* **New GUI elements & Fonts**
* **Removed Level Editor**
  * *It makes code heavier, you are always able to use it in other mods.*
* **Name & Guild auto-filling**
  * *These fields will be now automatically filled on launch so you do not need to press load each time.*
* **Name & Guild preview**
  * *It also applies color if you use **HEX** color codes.*
* **Better Guild tag field**
  * *You can make multi-line guild tag by pressing **[Enter]** in that field.*

![Main Menu/Servers](https://i.imgur.com/fOcVu6C.png)
* **Added Connection Protocol switcher**
  * *You can choose what protocol to use in Server tab.*
    * **UDP** aka **User Datagram Protocol** is an AoTTG default protocol. That is lightweight fast protocol but unsecure.
    * **TCP** aka **Transmission Control Protocol** is a new protocol added. It is slower and heavier protocol than UDP, but it is secured.
    * **WS** aka **WebSocket** protocol is a new protocol added. It is heaviest and the most unstable protocol of all but it grants the most secured connection so no one will be able to disconnect you from the server. I do not recommend to use this protocol since it might cause high ping with time.
    * [Read more about protocols](https://www.diffen.com/difference/TCP_vs_UDP)

### Single
![Single](https://i.imgur.com/AAdtIMI.png)
* **Added preview pictures**
* **Added settings auto-save**
  * *It will remember your last choose, so you do not need to choose camera, character etc. each time.*

### Multiplayer
#### Server List
![Multiplayer/Server List](https://i.imgur.com/S2zxbTU.png)
* **Added advanced filters**
  * *Use ';' in Key Words text field for multiple-key searching.*
* **Added Offline mode.**
  * *Now you can play Multiplayer maps without internet connection.*
#### Server Creation
* **Added presets**

***

### Pause Menu
* **Added new pages**
* **Sorted settings**
#### Game
![Pause Menu/Game](https://i.imgur.com/jx135Xn.png)
##### Camera
* **Cameras switcher**
  * *Choose cameras you will change between using Camera Change hotkey.*
* **Static FoV**
  * *As you could notice this game has dynamic **Field of View** which increases when you have some speed. With this feature you can set your own static **FoV** that will not be changed.*
##### Resources
* *Everything here explains itself.*
##### User Interface
* **Legacy Labels**
  * *Makes all **UI** labels **RC-like.***
* **Hide Everything**
  * *Hides all **UI**. Requires restart.*
* **Damage Feed**
  * *Damage Feed counter from **RRC** but improved. Now it works in Single and counts your damage feed correct as it should do. Turn this off if you feel FPS drops.*
##### Misc
* **Body Lean**
  * *Switch if off for **Legacy** movement.*
* **Chat Feed separate window**
  * *You can now show **Chat Feed** in separate window on the bottom right.*
* **Fixed Minimap**
  * **You do not need to restart anymore to see minimap.**
* **Added AHSS Damage speedometer**
  * *Choose what type of shot should game calculate, **Single**, **Double** or **Both**.*
* **Cannon Settings**
  * *You can spawn your own movable cannon by pressing **Cannon Spawn** [Hotkey](#Rebinds).
#### Server:
* **All settings have been sorted.**
##### Titans
![Pause Menu/Server/Titans](https://i.imgur.com/1KPibWY.png)
* **Minimum Damage has been renamed to Armor.**
##### Humans
* **Endless mode has been renamed to Auto Revive.**
##### Misc
![Pause Menu/Server/Misc](https://i.imgur.com/JrwyPZt.png)
###### Chat
* **Chat Logger** 
  * *All chat will be logged in **DATA/chat.txt**. You can clear this file by pressing **Clear***
* **Arrivals Announcer**
  * **It will be send announce joined and disconnected player names in chat.**
* **Legacy Chat**
  * Makes chat **RC-like**.
* **Chat Background**
  * *Adds customizable background to chat.*
  * **Opacity**
    * *The more value, the darker background.*
  * **Cache**
    * *The more value, the more messages you can scroll in chat. May affects your performance.*
* **Chat Settings**
  * *Customize chat at your own.*
* **Bold and Italic buttons above Welcome Message**
  * *Adds **HTML** tags to the text area.*
###### Protection
* **Anti Revive**
  * *It will kill anyone who was illegal revived.*
* **Anti Guests**
  * *Auto ban **GUESTS**.*
* **Anti Abusive mods**
  * *Auto ban abusive mods users such as **Tokyo Ghouls**, **Hyper Mega Cannon** etc.*
###### Control Panel
![Pause Menu/Server/Control Panel](https://i.imgur.com/zA8DfIq.png)
* **Provides deep information about all players and also grants you easier control over players and server.**
* **Request Skin**
  * *Sends chosen player a request to get his human skin.*
* **Hide Server**
  * *Hides server from appearing in server list.*
* **Close Server**
  * *Closes Server and sends other players **Result Table**.*

#### Video & Audio:
![Pause Menu/Video & Audio](https://i.imgur.com/ZGmVTaN.png)
##### General
* **FPS Lock**
  * *Locks your **FPS**. Cannot be less than 60. Use "0" to disable it.*
##### Advanced
* **Anisotropic Filtering**
  * *Increases textures quality.*
* **Anti-Aliasing**
  * *Improves the appearance of polygon edges, so they are not "jagged", but smoothed out on the screen. Affects your performance a lot.*
* **Blend Weights**
  * *Number of bones that can affect a given vertex during an animation.*
* **Mipmapping**
  * *Increases skins quality.*
* **Draw Distance**
  * *How far you can see objects.*
* **Shadow Distance**
  * *How far you can see shadows. **Quality** must be **Fast** or higher.*
* **Shadow Projection**
  * *Choose which method to use for projecting shadows from a directional light.*
    * **Close Fit**
      * *Renders higher resolution shadows but they can sometimes wobble slightly if the camera moves.*
    * **Stable Fit**
      * *Renders lower resolution shadows but they don’t wobble with camera movements.*    
* **Shadow Cascades**
  * *A higher number of cascades gives better quality but at the expense of processing overhead.*
##### Visuals
* **Wind**
  * *Applies **Wind** effect when you fly.*
* **Blur**
  * *Applies **Blur** effect. It doesn't depend on **Quality** anymore.*
* **Custom Ambient**
  * *You can set your own **Ambient** for each daytime.*
* **Custom Fog**
  * *You can set your own **Fog** settings.*
* **Custom Light**
  * *You can set your own **Light** settings.*
#### Rebinds
##### Misc
![Pause Menu/Rebinds](https://i.imgur.com/1EcX5si.png)
* **New binds**
  * *Added custom rebinds to the **Misc** tab.*
* **Restart**
  * *Restarts the game and clears all players stats.*
* **Screenshot**
  * *Captures a screenshot to the **DATA/Screenshots/***
* **Infinites**
  * *Enables/Disables infinite **Gas**, **Blades** and **Bullets**.*
* **Pause**
  * *Sets pause.*
* **Cannon Controls**
  * *Movable cannon that can be configured in [Pause Menu/Game/Misc](#Game).*

#### Bombs 
![Pause Menu/Bombs](https://i.imgur.com/0EDfNJy.png)
* **Apply feature**
  * *Stats and color applies immediately.*
* **Random Bomb Color**
  * *Each explode will be random color.*
* **Color pallet**

#### Skins
##### Human
![Pause Menu/Human](https://i.imgur.com/Xl89KPB.png)
* **Local appearance type**
  * *The only you will see your skin.*
* **Better blade trails.**
  * *They don't blink/glitch anymore.*
* **Liquid appearance**
  * *Makes them **Water-like**.*

![Pause Menu/Human/Blade Trails](https://i.imgur.com/lOhfyT7.png)
* **Frame rate**
  * *The bigger the value, the longer the trails will be. Set 120 for the best appearance.*
* **Infinite lifetime**
  * *They will never be faded.*
* **Unlimited presets**
* **Rename feature**
* **Copy & Paste features**
  * *You can copy all skins from one preset and then copy it to another preset.*
* **Apply feature**
  * **You do not need to restart anymore.**

##### Location
![Pause Menu/Locations](https://i.imgur.com/aV9jxwp.png)
* **Local appearance type**
  * *The only you will see your skin. You will see it even if you are not MC.*
* **Unlimited sets count**
* **Rename feature**
* **Export/Import feature**
  * *Stores/Restores all skins to/from the **DATA/Skins/***
* **Apply feature**
  * *As stated before.*
* **Request feature**
  * *Sends **Master Client** a request to get current **Location Skins**.*
* **Fog, Ambient & Light control**
  * *Set unique settings for each skin set. It also shares between mod users.*
* **Particles**
  * *Creates beautiful particles in the air. Affects a lot your performance!*

#### Custom Map
![Pause Menu/Custom Map](https://i.imgur.com/lwM0yJv.png)
* **Unlimited sets count**
* **Request**
  * *Sends **Master Client** a request to get his **Map Script**.*

***

### Commands
* **Removed /room max;**
* **/aso damage**
  * *Sets ASO settings on the server.*
* **/aso kdr**
  * *Preserves players KDR's from disconnects*
* **/aso racing**
  * *Racing will not restart on finish*
* **/ban <id>**
  * *Adds player to the ban list so that player will not be to join your server.*
* **/unban <id>**
  * *Removes player from the ban list.*
* **/banlist**
  * *Shows list of the banned players.*
* **/clean or /clear**
  * *Cleans your chat. Add one more "/" to clean all chat.*
* **/kick <id>**
  * *Kicks player from the server.*
* **/mute <id>**
  * *Adds player to the mute list so you will not receive any messages from that player.*
* **/unmute <id>**
  * *Removes player from the mute list*
* **/mutelist**
  * *Shows list of the muted players.*
* **/pause**
  * *Sets the pause on the server.*
* **/unpause**
  * *Removes pause from the server.*
* **/reconnect**
  * *Reconnects to the current server.*
* **/resetkd**
  * *Cleans your stats.*
* **/resetkdall**
  * *Cleans all players stats.*
* **/restart**
  * *Restarts the game*
* **/revive <id>**
  * *Revives player.*
* **/reviveall**
  * *Revives all players.*
* **/room close**
* *Closes the server and sends Result Table to other players so no one be able to join the server.*
* **/room hide**
  * *Hides the server from appearing on the server list.*
* **/room open**
  * *Opens the server if it was closed before.*
* **/room show**
  * *Makes room visible on the server list.*
* **/room slots <count>**
  * *Sets slot on the server.*
* **/room time <time>**
  * *Sets time on the server.*
* **/rules**
  * *Shows all settings enabled on the server.*
* **/spectate <id>**
  * *Set spectator camera to the player.*
* **/specmode**
  * *Joins spectator mode.*
* **/team <num/name>**
  * *Joins team **[0] Individual**, **[1] Cyan** or **[2] Magenta**.*
* **/tp <id>**
  * *Teleports to the player.*

***

### Chat
* **Space after ":"**
  * *It looks much better, trust me.*
* **Scroll**
  * *Set how many messages to keep in Pause Menu > Server > Misc.*
* **Background**
  * *So now it's easier to check messages.*
***

### Protection
* **Kill protection**
* **Event 228 protection**

***

### Server
* **Auto-Reconnect**
  * *If you will be disconnected from someone.*

***

### Unsorted
* **Better Camera Control**
  * *Join spectator mode "/specmode" and press M.*
* **Disabled deaths by suicide count**
  * *If you die by suicide, death will not be added to your stats.*
* **Discord RichPresence**
  * *Sends your game status to the Discord.*

![RP](https://i.imgur.com/EMsAYuI.png)