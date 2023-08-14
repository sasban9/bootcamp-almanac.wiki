So I have struggled a lot with trying to figure out where she runs that node.js app.js as it doesnt work for me at all, doesnt matter where i run it from PowerShell, Git Bush or from VS Code, my luck is i am on one more course where we got through mongoose and here what i did.

I use GITBUSH to work with data base (so it may be different for you whatver terminal you use, but if you would give it a try go ahead)

1. Run mongod to start your DB

2. Open another windiw and run mongosh, show dbs etc

3. install mongoose npm package

4. In vs code put these two lines of code instead the ones from the video

const mongoose = require("mongoose");mongoose.connect('mongodb://127.0.0.1:27017/fruitsDB');

5. Other steps follow as it the video about fruitSchema and etc.

6. Insted of typing node app.js (Idk where, maybe i am a bit silly) just press Run Code triangle at the top of VS Code window where you work, it will start running and you will see something like [Running] node "c: \Users etc... (wherever you keep your files)"

7. Go to the window of gitbush where you can track your Data bases (the one you typed "mongosh" in)

use fruitsDB, then

check db.fruits.find()

This way i was able to track what i add in my vs code inside of data base and somehow follow this section of the videos.