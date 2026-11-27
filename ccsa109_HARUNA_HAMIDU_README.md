# CCSA109 Assignment: Application Control and URL Filtering
# BY
**Student Name:** Haruna Hamidu
**Student ID:** C11_2026_CCSA_17060

---

## Section A: Short Answer

### 1. How do Application Control and URL Filtering work together?
They work together to help an organization maintain network security by controlling the applications employees use and the websites they can access. This helps the organization manage both application usage and web traffic.

### 2. Where are they configured, and what is one advantage?
Both are part of the Access Control Policy. One advantage is that administrators can manage application and website access through a unified and granular rulebase, making it easier to apply and enforce security rules in one place.

### 3. How does Application Control identify applications?
Application Control uses application signatures to identify the application responsible for a traffic flow.

### 4. How does URL Filtering categorize URLs?
URL Filtering categorizes URLs by checking them against an online database that groups websites into categories.

### 5. Three benefits of Application Control
1. It helps prevent unauthorized application usage.
2. It reduces security risks.
3. It helps the organization enforce its policies and compliance requirements.

### 6. Four benefits of URL Filtering
1. Protecting users from malicious websites
2. Restricting access to inappropriate or illicit websites
3. Helping control bandwidth usage
4. Reducing legal liability

### 7. The four use cases
1. Monitor Applications
2. Block Applications and Inform Users
3. Limit Application Traffic
4. Block Sites

### 8. Why should the URL categorization database be kept updated?
It should be kept updated so that website categorization remains accurate and the organization can block newly identified malicious or unwanted websites effectively.

### 9. The four recommended services
1. HTTP
2. HTTPS
3. HTTP_proxy
4. HTTPS_proxy

### 10. What are custom URL categories?
Custom URL categories are categories created by an organization to group particular websites according to its own needs. They are useful when an organization wants to apply specific access rules to websites that are important to its work or internal policies.

---

## Section B: Explain and Differentiate

### 11. Difference between Application Control and URL Filtering

| Point of comparison | Application Control | URL Filtering |
|---|---|---|
| **What it controls** | Controls the use of applications on the network. | Controls access to websites based on their URLs. |
| **How it identifies items** | Uses application signatures to identify an application in a traffic flow. | Uses an online database to categorize URLs. |
| **Main risks it reduces** | Helps prevent unauthorized application use and reduces related security risks. | Helps protect users from malicious websites and restricts inappropriate or illicit sites. |
| **Example** | An administrator can monitor or block an application that employees are not allowed to use. | An administrator can block access to a website category considered malicious or unrelated to work. |

### 12. How do they work together within the Access Control Policy?
Application Control and URL Filtering provide two related forms of control within the Access Control Policy. Application Control identifies applications being used on the network and allows administrators to monitor, block, or limit them. URL Filtering controls the websites users can visit by checking URLs against an online categorization database.

Used together, they help an organization manage application usage and web access under one policy. They can also work with other security measures, such as HTTPS Inspection and Content Awareness, to provide more comprehensive protection.

Real-time updates to application signatures and URL categories are important because applications and websites change over time. Updated information helps the gateway identify applications and categorize websites accurately, so the organization can respond to emerging threats.

### 13. Explain the following statements

**(a) Application Control and URL Filtering should not be used in the same rule.**
The module advises administrators not to combine them in one rule because doing so might cause improper rule matching. Keeping them in separate rules helps avoid the matching problem described in Check Point sk174045.

**(b) Applications are matched by default on their recommended services, and this setting can be changed.**
By default, an application is matched using the services recommended for it. The administrator can change this matching setting when required by the organization's policy. For web browsing, the recommended services listed in the module are HTTP, HTTPS, HTTP_proxy, and HTTPS_proxy.

---

## Section C: Application

### 14. Company network security requirements
The company can use the four Application Control and URL Filtering rule scenarios in its Access Control Policy to meet the requirements:

**(a) Monitor which applications employees are using: Monitor Applications**
This use case allows the administrator to observe the applications employees use without immediately blocking them. The benefit is that the company can understand application usage and identify applications that may need tighter control.

**(b) Block unauthorized applications and inform users when access is blocked: Block Applications and Inform Users**
The administrator can create a rule to block applications that are not permitted and provide information to users when their access is blocked. The benefit is that unauthorized application use is reduced and employees understand why access is unavailable.

**(c) Limit the traffic of selected applications: Limit Application Traffic**
This use case allows the company to restrict or limit traffic associated with selected applications. The benefit is better control of network resources and reduced impact from applications that use too much bandwidth.

**(d) Block malicious and non-work-related websites: Block Sites**
URL Filtering can be used to block website categories that are malicious or not related to work. The benefit is that employees are less exposed to harmful websites and can use the internet in a way that supports the organization's rules.

**Granular policies based on users or groups** can be used to give different employees different levels of access. For example, an administrator can create rules for a particular department or user group, allowing applications needed for their duties while blocking or limiting applications and websites that are not appropriate for them. This makes policy enforcement more specific instead of applying exactly the same controls to every employee.

### 15. The five steps of the high-level workflow

1. **Plan the deployment.**
   Review the deployment requirements and verify them in the R82 Release Notes. The module also identifies General Properties as part of the planning checklist.

2. **Enable Application Control and URL Filtering.**
   In SmartConsole, open *Gateways & Servers*, select the relevant gateway or cluster (the module demonstration uses `A-GW-Cluster`), open *General Properties*, and go to the *Network Security* tab to enable the features.

3. **Create Application Control and URL Filtering rules.**
   Open *Security Policies*, go to *Access Control*, and create the required rules in the Access Control Policy.

4. **Publish the session changes.**
   Publish the changes made in the SmartConsole administrator session so that the changes are saved and made available for policy installation.

5. **Install the policy.**
   Install the Access Control Policy on the relevant Security Gateway or cluster so that the configured rules take effect.
