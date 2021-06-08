import frida, sys

def on_message(message, data):
	if message['type'] == 'send':
		print("[*] {0}".format(message['payload']))
	else:
		print(message)

APP = "kr.co.welcomebank.omb"

jscode = """

console.log("[*] frida code is start!!");
            
Java.performNow(function() {

    var Activity = Java.use('android.app.Activity');
    let lastActivity = null;
    Activity.onResume.implementation = function () {
        lastActivity = Java.retain(this);
        this.onResume();
        console.log("activity : " + lastActivity);
    };
});

"""

try:
	device = frida.get_usb_device(timeout=10)
	print("[*] frida.get_usb_device")
	pid = device.spawn(APP)
	print("[*] {} is being spawned. (pid: {})".format(APP, pid))
	session = device.attach(pid)
	print("[*] {} is being attached. (pid: {})".format(APP, session))
	device.resume(pid)
	script = session.create_script(jscode)
	script.on('message', on_message)
	print('[*] Running Hook')
	script.load()
	sys.stdin.read()
except Exception as e:
	print(e)