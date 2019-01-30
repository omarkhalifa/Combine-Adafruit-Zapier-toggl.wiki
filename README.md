# Combine-Adafruit-Zapier-toggl
Manual by Omar Khalifa

By following the instructions in this manual is it possible to make a fully functional setup between Adafruit, Zapier and Toggl.
*Make sure that you have a working internet connection and a up-to-date webbrowser.* 

# Setup a Adafruit IO Account

*Adafruit is an Internet of Things platform where you can make online sensor data visible in a so called "feed"* 

You have to make an account if you want to make use of Adafruit IO. So the first step is to make an account with an dashboard.
1. Go to https://io.adafruit.com/ , click on "Get Started for free" and make an account.
2. Go to the left sidebar and click "Dashboards", create a new dashboard and give your dashboard a name. *If you don't see "Dashboard" in the left sidebar, make sure that you used the previous links. Make sure that you are not on https://www.adafruit.com/ .*
3. It's time to create a Adafruit IO Key. Look for the "Adafruit IO Keybutton" (AIO Key). Receive your key by clicking on the key button. *If you can't find the key button then it's also possible to go to "settings" in the menu on the left and find the AIO key there.*
4. Your AdafruitIO Key should appear on your screen. Make sure you don't forget to save te AIO key because you need it later.
5. Its time to make a feed. You can find "feeds" in the menu on the left. Make a new feed and call it "toggl". *You can give your feed a different name but it's easier for now to call it "toggle".*

At this point you have a decent Adafruit setup. We will come back later to receive values from the feed.
This is the end of the Adafruit setup. If you want to learn more about adafruit and learn more than the basics you can find info at https://learn.adafruit.com/series/adafruit-io-basics.

# Zapier
*Users can use Zapier to make triggers and send the value to their personal Adafruit IO feed*

1. We start by creating an account. Go to https://zapier.com/ and click on the "Sign up" button in the top right.
2. Start by making a zap. Click on the "Make a Zap!" Button to create a zap. *Make sure that you are logged in!*
3. It's time to make new triggers. Typ "Toggle" in the search bar and look for the power button icon in the list.
4. When you click on Toggle there will appear a screen with 3 options: New project, New Time Entry, New Time Entry Started. We will use "New Time Entry Started". We use this one so every time you log in on your Toggl account this trigger get started again.
5. To link Zapier and Toggl we have to connect the acounts. Click "Connect an Account"
6. 



