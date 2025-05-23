# Prerequisites

You need Cmake, Sfml Version 2.6.1 is what I mainly code in but geebee-dlac(gian) has his own plans for 3.0.1 so this wiki might be edited later, a compiler mingw, clang, g++ whatever rocks your boat. 

# 2. Building the Game (General CMake Steps)

Now if your a terminal git enjoyer like me you can always clone the repo the cool way, by running to your terminal and type these lines 

### Step 1:
> git clone https://github.com/geebees-dlac/Celestial-Speedrun.git
> cd Celestial-Speedrun
> "Create the Build Directory"
> mkdir build
> cd build

Step 1 (alternative)
> download the release (god knows if it happens, but you can copy the src and assets one by one if i dont release one)

### Step 2: Configure with Cmake
> once the repo loads in your vscode with your proper requirements set, a popup will automatically load asking you for the handler for your cmake files or compiler idk but you click what you need

### Step 3: Compile

### Step 4: Run


# Common Issues
theres always an issue on font loading for mac that i never got around on so what you do is go to your terminal and run this
"cd /Users/"your_user_name"/Desktop/Celestial-Speedrun/build/bin"
and then this "./main"

this assumes you made it on main else you have to find it manually using the vscode, go build, bin, main, open in finder, hold options, you will see a file path, right click, copy filepath, cd then ctrl paste and then the second command

im assuming you are reading these important steps else it wont work, or you are using windows which is superior :'') so this part is not needed for you 