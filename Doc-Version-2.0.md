# Welcome to Frankinator 2 Wiki

### GCP Server Payments
##### Follow these steps below:

- Go to http://console.cloud.google.com/

- Login with:

	username: frankinator2.4ds@gmail.com

	password: *****

- Goto to top left caret and click on 'Billing'

- Click on 'Payment overview'

- Click on PAY NOW

- Click on the drop down and select 'Add credit or debit card' to add card details.

- Check 'Use this payment method for future recurring payments for the service'

- Click on 'MAKE A PAYMENT' to finish.

### Domain(http://www.gdsahub.com) Payments/Renewal
###### Follow these steps below:
- Go to http://www.godaddy.com

- Login with:

	username: frankinator2

	password: *****

### Frankinator Email
`Please note that this mail is tied to the server and thus should be monitord for updates`
- Go to http://mail.google.com

- Login with:

	username: frankinator2.4ds@gmail.com

	password: *****
	
### GCP Console Management
- Go to http://console.cloud.google.com/

- Login with:

	username: frankinator2.4ds@gmail.com

	password: *****
- Click on the caret/menu at the top left menu

###### Access Web instance:
- Select 'Compute Engine' then select VM instances
- Under the 'Connect' column click on SSH to access the console

###### Access database instance:
- Select 'SQL' then select db instance

###### Start Web Server:
- /opt/wildfly12/bin/standalone.sh -b 0.0.0.0 -bmanagement 0.0.0.0 &
###### Start Web Server:
- /opt/wildfly12/bin/standalone.sh -b 0.0.0.0 -bmanagement 0.0.0.0 &
###### Restart Web Server:
- /opt/wildfly12/bin/jboss-cli.sh --connect command=:reload
###### Shut down Web Server:
- /opt/wildfly12/bin/jboss-cli.sh --connect command=:shutdown

###### Free up disk space:
- sudo find /tmp -name "*.JPG" -delete
- sudo find /tmp -name "*.JPEG" -delete
- sudo find /tmp -name "*.PNG" -delete
- sudo find /tmp -name "*.jpg" -delete
- sudo find /tmp -name "*.jpeg" -delete
- sudo find /tmp -name "*.png" -delete
