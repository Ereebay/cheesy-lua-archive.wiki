# Welcome
You're probably here because you're interested in creating stuff using the Lua Scripting functionality that is part of [Custom Shaders Patch](https://acstuff.ru/patch/) for Assetto Corsa.

I'm going to run through as many of the basics as I can to get you started. I will NOT be covering how to code, that is your own adventure.

# General Steps

1. Download CSP 1.76 or newer
   
   This was the first major release that publicly opened Lua scripting.

   (NOTE: I would always recommend using the latest non-preview build for public development)

2. Install CSP into your AC install

3. Navigate to \assettocorsa\extension\internal\lua-sdk

   Here you will find all the libraries specific to the script you want to make. It is VITAL you know how to use the control + F (aka search)
   function in your text editor, 90% of answers is one search away. If you can't find a value, or a function, it won't be available for that script type.

4. Read the README.md file

5. Ensure the Lua Debug app is enabled in CSP > GUI > Developer Apps

   <img width="395" height="132" alt="image" src="https://github.com/user-attachments/assets/438e3ae2-13b9-462f-9302-de365c44210b" />
   
   You will then find this in-game at the bottom of the new app taskbar.
   
   <img width="293" height="184" alt="image" src="https://github.com/user-attachments/assets/48ae0c45-94ad-43d1-8098-859c77d6573b" />
   
   Once opened, it will show you:

   * a) If your script is running
  
   * b) Any errors it may have

   * c) Live debug, logs, and performance

# Important Wiki Pages

- [CSP Lua Apps](https://github.com/ac-custom-shaders-patch/acc-lua-sdk/wiki/Lua-apps)

  How to get create a Lua app.

- [CSP Lua Server Scripts](https://github.com/ac-custom-shaders-patch/acc-extension-config/wiki/Misc-%E2%80%93-Server-extra-options#online-scripts)

   The config required as part of the CSP Server Extra Options in order for clients to use the server scripts. Extra values [here](https://github.com/CheesyManiac/cheesy-lua/wiki/Extra-CSP-Server-Config-Values)

# Useful Resources

- [CSP Lua Source](https://github.com/ac-custom-shaders-patch/acc-lua-sdk)

   Useful if you want to understand how most functions work internally. This is usually behind on CSP Preview build libraries which come in their own download.

- [CSP Lua Examples](https://github.com/ac-custom-shaders-patch/acc-lua-examples)

  These contain some light examples of different script types. I will covering the same thing in more detail in other pages.

- [Internal CSP apps](https://github.com/ac-custom-shaders-patch/app-csp-defaults)

  These are found here \assettocorsa\extension\internal\lua-apps You can edit them locally to effect the in-game app. Note, they will be reverted if you change/reinstall CSP

- [CSP Paintshop App](https://github.com/ac-custom-shaders-patch/app-paintshop)

   This is a showcase of the CSP Lua API and what is possible. It works well and is good for showcasing some advanced functions. It is imperative that you read the README on how to install it.
