In your terminal, run `ifconfig` to determine your IP Address on your local network.

In `ProcedureFirebaseInstanceIdService.java`, set the constant `SERVER_URL` to your local IP Address. 

e.g.

    public static final String SERVER_URL = "http://192.168.2.59:8000";



