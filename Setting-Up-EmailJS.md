
<div align="center">
  <img alt="Logo" src="https://raw.githubusercontent.com/rashash-io/developer-portfolio/refs/heads/main/public/logo1000.webp" width="100" >
</div>

<h1 align="center">
  Setting Up EmailJS
</h1>

### What is EmailJS
EmailJS is a free service which manages the sending of emails from your react app without worrying about any backend setup or SMPTP servers etc.. 
You get to send 200 emails / month free of charge, if you exceed this quota, they have good pricing plans.
<h3>Why do we need it?</h3>
We will need it at the contact page when users want to leave you a message

## Getting Started
Signup for up an account at <a href="https://www.emailjs.com/">https://www.emailjs.com/</a>
<h2 >Step #1: Setting Service ID</h2>

Then navigate to Email Services > Add new service. Then login with an email address. This email address will be the one that will be sending the email messages to your email. It could be a dummy email or an email that's not your primary.
Connect an email by adding a service, in this case I used gmail.
note the id next to `Service ID`, save it for later, we will need for the `.env` file
<hr/>
<div align="center">
  <img align="center" width="60%" src="https://i.sstatic.net/hzFZ9.png"/>
</div>
<hr/>

<h2 >Step #2: Setting up Template</h2>

Now navigate to templates. Create a new or modify the current one doesn't really matter. Then paste the following code into it, save it and save the `teplate ID` for later, we will need it for the `.env` file

```bash
Name: {{{name}}}
Email: {{{email}}}
Phone: {{{phone}}}
Selection: {{{select}}}
Message: {{{message}}}
```
Then to the right there is an input for `To Email`. This will be the email that the messages are sent to. Type your email. As for the subject write something your eye will catch easily like `Portfolio - New Message` for ex.
<hr/>
<div align="center">
 <img width="50%" src="https://i.sstatic.net/zqDWr.png"/>
<img width="80%" src="https://i.sstatic.net/Jlyjq.png"/>
</div>


## Step 3: Get your API Key
You can find your API Keys by going to Account > General
**Make sure to activate allow use of public key**
under API Keys -> Public Key
Save your API Key, we will need it for the `.env` file for the `YOUR_USER_ID` variable.
<div align="center">
<img src="https://i.sstatic.net/0pc1M.png"/>
 </div>