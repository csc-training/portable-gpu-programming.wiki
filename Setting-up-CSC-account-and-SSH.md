# Setting up a CSC account

1. Create a CSC account if you do not have one already
   - If you are from an institution in Finland: Please create the account with Haka or Virtu following the instructions here: https://docs.csc.fi/accounts/how-to-create-new-user-account/
   - If you are from an institution outside Finland: Please register here: https://my.csc.fi/csc-customer-registration
     - **Mandatory: use the e-mail address provided by your organisation**
     - In the "Additional Information" page choose "Other reason" and write "CSC Training"
2. Activate multi-factor authentication as described here: https://docs.csc.fi/accounts/mfa/
3. Check the sufficient identity assurance level of your account in the profile page: https://my.csc.fi/profile/
   - If your assurance level is low, raise it by following the instructions here: https://docs.csc.fi/accounts/strong-identification/
   - Note: Roihu can be accessed only if your identity assurance level is medium or high
4. Request membership in the compute projects for both Roihu and LUMI (separate projects) by following the links received via email
   - **You will be granted access to the compute projects starting on Tuesday, August 4. Once your access has been activated, you will be able to proceed with the next steps.**
5. Wait until you receive an email that you have been added to the projects
6. Read and accept the terms of service for both Roihu and LUMI in their corresponding projects at MyCSC as described here: https://docs.csc.fi/accounts/how-to-add-service-access-for-project/

# Setting up SSH

1. Install SSH client on your laptop and set up SSH keys as described here: https://docs.csc.fi/computing/connecting/ssh-keys/
   - Follow the instructions matching the operating system of your laptop
2. Once you have copied the public key to MyCSC, wait a few hours for the key to activate on Roihu and LUMI
3. Test the SSH connection as described here: https://docs.csc.fi/computing/connecting/
   1. For Roihu, obtain the SSH certificate as described and test `ssh <username>@roihu-gpu.csc.fi`. If you get the following output, then you are all set! Type `exit` to end the SSH session.

      <img width="713" height="284" alt="image" src="https://github.com/user-attachments/assets/afff7a7f-dbd0-48ae-8de5-8de402bf7147" />

   2. For LUMI: `ssh <username>@lumi.csc.fi`. If you get the following output, then you are all set! Type `exit` to end the SSH session.
      ```raw
       *  ▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒  *   *      *  
                                                             *      *  *    
         * ████       ████   ████   █████▄    ▄█████   ████     *     *     
       *   ████       ████   ████   ████ █▄  ▄█ ████   ████         ,    *, 
           ████       ████   ████   ████  ████  ████   ████  *   *  |\_ _/| 
           ████       ████   ████   ████   ▀▀   ████   ████   *    .| ." ,| 
        *  ████       ████   ████   ████        ████   ████        /(  \_\) 
           ████       ████   ████   ████        ████   ████       /    ,-,| 
       *   ████▄▄▄▄▄  ▀███   ███▀   ████        ████   ████ *    * /      \ 
           █████████    ▀▀███▀▀     ████        ████   ████  * ,/  (      * 
       *                                                     ,/       |  /  
        * ▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒/    \  * || |  
                       *              *               ,_   (       )| || |  
      *   *    *    The Supercomputer of the North  * | `\_|   __ /_| || |  
              **               *            * *       \_____\______)\__)__) 
         .********----------*******-------******----------****************. 
      ....
      ```
4. Wait for the course to start. Please do not use the compute and storage resources of the course compute projects before the course.
   We'll explain how to use Roihu and LUMI during the training.
