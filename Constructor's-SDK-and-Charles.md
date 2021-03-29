# Debugging Constructor's SDK with Charles Proxy
​
Constructor's SDK communicates with Constructor's servers using HTTPS requests.  This tutorial will allow you to spy on requests and responses to validate that tracking events and requests for results work as expected.  
​
Your computer and your test device will need to be on the same WiFi network for this to work.  We will be proxying traffic from your device to Constructor's servers through your computer so that we can view the requests and responses in plain text.

Make sure that you are connected to whatever VPN you need to be connected to in order to access other domains outside of Constructor i.e (http://staging.yourdomain.com)

Note: Android apps may have additional network configuration in production builds to make this work.
​
# Install and start Charles Proxy
* Install Charles proxy from https://www.charlesproxy.com/
* Start Charles proxy
* Enable SSL proxying for *.cnstrc.com 
<kbd>
<img width="600" alt="Screen Shot 2021-03-16 at 2 11 55 PM" src="https://user-images.githubusercontent.com/45833304/111708219-abe29f00-8802-11eb-9caf-f9fafb46c02e.png">
</kbd>
<br/><br/>
<kbd>
<img width="600" alt="Screen Shot 2021-03-16 at 2 12 44 PM" src="https://user-images.githubusercontent.com/45833304/112510999-3c633700-8d4f-11eb-9879-564700382755.png">
</kbd>
​

# Get the IP Address and port to send traffic from your device through your computer
* Option + click on the WiFi symbol on macOS to get your device's local IP Address (192.168.x.x)
* Go to Proxy / Proxy Settings > to discover the port to connect your device to (8888)
<kbd>
<img width="600" alt="Screen Shot 2021-03-16 at 2 08 26 PM" src="https://user-images.githubusercontent.com/45833304/111381642-355b6b00-8663-11eb-926b-bd1d929063c7.png">
</kbd>
<br/><br/>
<kbd>
<img width="600" alt="Screen Shot 2021-03-16 at 1 34 41 PM" src="https://user-images.githubusercontent.com/45833304/111381684-42785a00-8663-11eb-9d33-bb521524791c.png">
</kbd>
​

# Connect your Android to your computer 
* Go to your WiFi settings, select your current WiFi network, and edit your proxy settings from None to Manual
<kbd>
<img width="200" alt="Screen Shot Mobile 1" src="https://user-images.githubusercontent.com/45833304/111382349-1b6e5800-8664-11eb-9118-11356c687be7.jpg">
</kbd>
<kbd>
<img width="200" alt="Screen Shot Mobile 2" src="https://user-images.githubusercontent.com/45833304/111382347-1b6e5800-8664-11eb-81be-ffc3d4f6b236.jpg">
</kbd>
<kbd>
<img width="200" alt="Screen Shot Mobile 3" src="https://user-images.githubusercontent.com/45833304/111382345-1ad5c180-8664-11eb-8f34-cce9b17e9274.jpg">
</kbd>
<kbd>
<img width="200" alt="Screen Shot Mobile 4" src="https://user-images.githubusercontent.com/45833304/111382344-1ad5c180-8664-11eb-911d-36c522e82545.jpg">
</kbd>
<kbd>
<img width="200" alt="Screen Shot Mobile 6" src="https://user-images.githubusercontent.com/45833304/111382337-190bfe00-8664-11eb-9cfa-85f9514d92af.jpg">
</kbd>
<kbd>
<img width="200" alt="Screen Shot Mobile 7" src="https://user-images.githubusercontent.com/45833304/111382333-17423a80-8664-11eb-8d28-80db86b60532.jpg">
</kbd>
<br/><br/>

* Set your proxy hostname to the IP Address of the device that has Charles running (192.168.x.x)
* Set your proxy port to the port that Charles is running on (8888)
<kbd>
<img width="200" alt="Screen Shot Mobile 5" src="https://user-images.githubusercontent.com/45833304/111382343-1a3d2b00-8664-11eb-9f8d-a88d39117a27.jpg">
</kbd>
<br/><br/>

* In Charles, allow the incoming connection from your Android Device
* From a browser on your device, visit  http://chls.pro/ssl and download the SSL certificate from Charles
* Go to Settings > Security > Scroll down and click on Advanced > Encryption & credentials > Install a certificate > CA certificate > Install anyway 
* Find the file and click on it to install (It should be located in the Downloads folder. Click on the hamburger menu on the top left to access it)
​
# From Charles Proxy
* Clear existing traffic
* Toggle to sequence instead of structure
<kbd>
<img width="600" alt="Screen Shot 2021-03-16 at 2 51 56 PM" src="https://user-images.githubusercontent.com/45833304/111703944-9fa71380-87fb-11eb-92de-c7d9dd4f868c.png">
</kbd>
<br/><br/>

* Filter traffic on cnstrc.com
* Snoop on HTTPS traffic
* Trigger events/requests within the app
* Make sure that you can see both requests and responses (responses will be in plain text if the SSL certificate installed correctly)
<kbd>
<img width="600" alt="Screen Shot 2021-03-18 at 2 51 50 PM" src="https://user-images.githubusercontent.com/45833304/111703770-58208780-87fb-11eb-8bcc-398723399b1d.png">
</kbd>
​

​
# When you are done
* Remove the proxy setting on your device