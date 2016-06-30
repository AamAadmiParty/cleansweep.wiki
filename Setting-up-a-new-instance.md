Setting up a new instance requires taking care of lot of things. We usually setup an instance for a state and the following instructions assumes that.

1. The list of places in the state, including districts, assembly constituencies, polling booths etc. 

  This information is usually available on the election commission website of that state and that need to be extracted from those HTML pages. There is some sources which may already have that data. Checkout the following sources and make sure that are up to date.

  * https://github.com/anandology/election-directory
  * https://github.com/anandology/cleansweep-data

2. Once the website is setup, we need to configure the OAuth login for facebook, google and microsoft. The `callback_url` has to be set appropriately in each one of those settings.

3. We need to make sure the voter data for that website is ready. see <http://voter-lookup.missionvistaar.in/>.

4. We need to configure the SMS settings. This involves adding the SMS gateway credentials and the senderid to the config file.

5. We need to configure the SMTP settings for sending emails. It is suggested to use Amazon SES for this.

Once all these are ready, we need to set it on a server and configure the webserver to host the new domain.

After the website is ready, we need to do some more things to make the website usable.

1. Setup permission groups
2. Setup committee structures