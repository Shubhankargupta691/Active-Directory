# Active Directory Hosts

---

## Domain Controller: HYDRA-DC

<table border="1" cellpadding="6" cellspacing="0">
  <thead>
    <tr>
      <th>Username</th>
      <th>Password</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Administrator</td>
      <td>password@123456</td>
    </tr>
  </tbody>
</table>

## Active Directory Users

### Domain Administrator

<table border="1" cellpadding="6" cellspacing="0">
  <thead>
    <tr>
      <th>User</th>
      <th>Username</th>
      <th>Password</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Tony Stark</td>
      <td>marvel\tstark</td>
      <td>ts@123456#</td>
    </tr>
    <tr>
      <td>SQL Service</td>
      <td>marvel\SQLService</td>
      <td>MYpassword123#</td>
    </tr>
  </tbody>
</table>

---
<br>

> **NOTE 1:**
> During Active Directory assessments, always check the **SQL Server service account**. In most of the  environments, it is configured with **Domain Admin** or other high-privilege permissions, making it a potential path to full domain compromise if the account is compromised.

<br>

> **NOTE 2:**
> And also, don't forget to check the **Description** attribute of service accounts. In some environments, administrators mistakenly store plaintext passwords or other sensitive information there. This simple check can sometimes reveal valid credentials during an Active Directory assessment.


### Domain Users

<table border="1" cellpadding="6" cellspacing="0">
  <thead>
    <tr>
      <th>User</th>
      <th>Username</th>
      <th>Password</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Peter Parker</td>
      <td>marvel\pparker</td>
      <td>pp@123456#</td>
    </tr>
    <tr>
      <td>Frank Castle</td>
      <td>marvel\fcastle</td>
      <td>fs@123456#</td>
    </tr>
  </tbody>
</table>




## Local User Accounts

<table border="1" cellpadding="6" cellspacing="0">
  <thead>
    <tr>
      <th>Username</th>
      <th>Password</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Peter Parker</td>
      <td>spiderman@1234</td>
    </tr>
    <tr>
      <td>Frank Castle</td>
      <td>fs@123456#</td>
    </tr>
  </tbody>
</table>
<br>

> NOTE:
> In this lab, **Frank Castle** is a **local administrator** on both the **Peter Parker** system and the **Frank Castle** system.