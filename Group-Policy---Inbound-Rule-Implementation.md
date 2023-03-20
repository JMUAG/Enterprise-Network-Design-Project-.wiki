## Establishing a Group Policy for ICMP
* Head to _**Computer Configuration/Windows Settings/Security Settings/Windows Firewall with Advanced Security/Windows Firewall with Advanced Security/Inbound Rules**_
![image](https://user-images.githubusercontent.com/17182175/226267670-a8469567-9beb-4649-8ec4-a1f0d8c5047f.png)
* Lets create a new custom rule

![image](https://user-images.githubusercontent.com/17182175/226267828-baf78131-69ab-4c19-93c0-eab825ce779d.png)
* We want this to be applied to **All programs**

![image](https://user-images.githubusercontent.com/17182175/226267933-d0d6e1e3-e230-4c7e-87ad-eb4bc791a844.png)
* From the **Protocol Type:** drop down list select ICMPv4 and click **Customize**

![image](https://user-images.githubusercontent.com/17182175/226268166-bc5846f8-6a29-458e-bb9a-b6eeb9d6682a.png)
* We are going to want **All ICMP types** to be selected for this policy
* **If you are planning on limiting ICMP to specific types, then **Echo Request** should be allowed as a minimum**
![image](https://user-images.githubusercontent.com/17182175/226268623-64961647-ef47-4807-8726-3a66664ed7c0.png)

* If you would like to, you may choose to restrict what IP addresses ICMP is allowed to and from or check the **Any IP address** button to allow all then click **Next**

![image](https://user-images.githubusercontent.com/17182175/226268828-34ef3fb3-4f81-4866-90a2-3b631b407f15.png)
* Check the **Allow the Connection** button and click **Next**

![image](https://user-images.githubusercontent.com/17182175/226269072-c35d1ed1-d181-4035-a9ee-4947b74b318a.png)
* Choose what profiles the rule will apply to. You want to ensure that you check the **Domain** profile checkbox as a minimum and click **Next**

![image](https://user-images.githubusercontent.com/17182175/226269251-8cd0f4cd-18fd-4753-8a79-6791ef4902a9.png)
* Ensure that you have a meaningful name implemented on this rule for organizational purposes. Select **Finish** to exit and save the new rule

![image](https://user-images.githubusercontent.com/17182175/226269560-36f11fe4-5104-4280-8d1d-98d0bdf770fd.png)

