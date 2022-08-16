I'm not here to explain to you what is Frida but here you will find what make my life easy to understand the bluetooth communication between HappyLighting and controller.

```javascript
Java.perform(function () {
	var test = Java.use("com.qh.blelight.MyBluetoothGatt");
	console.log(test);
	test.sendDreamWM.overload("boolean", "int", "int").implementation = function (a,b,c){
	console.log("sendDreamWM")
	console.log(a);
	console.log(b);
	console.log(c);
	return this.sendDreamWM.overload("boolean", "int", "int").call(this, a, b, c);
	};	

	test.setDreamMod.overload("int", "int", "int", "int").implementation = function (a,b,c,d){
	console.log("setDreamMod")
	console.log(a);
	console.log(b);
	console.log(c);
	console.log(d);
	return this.setDreamMod.overload("int", "int", "int", "int").call(this, a, b, c,d);
	};	

	test.setMODY.overload("int", "int").implementation = function (a,b){
	console.log("setMODY")
	console.log(a);
	console.log(b);
	return this.setMODY.overload("int", "int").call(this, a, b);
	};	

	test.setMod.overload("int", "int").implementation = function (a,b){
	console.log("setMod")
	console.log(a);
	console.log(b);
	return this.setMod.overload("int", "int").call(this, a, b);
	};	

	test.setMsg.overload("java.lang.String", "int").implementation = function (a,b){
	console.log("setMsg")
	console.log(a);
	console.log(b);
	return this.setMsg.overload("java.lang.String", "int").call(this, a, b);
	};	

	test.setMusicColor.overload("int").implementation = function (a){
	console.log("setMusicColor");
	console.log(a);
	return this.setMusicColor.overload("int").call(this, a);
	};

	test.setMusicColor.overload("int", "double").implementation = function (a, b){
	console.log("setMusicColor 2 args");
	console.log(a);
	console.log(b);
	return this.setMusicColor.overload("int", "double").call(this, a, b);
	};

	test.setMusicColor1.overload("int", "double", "boolean").implementation = function (a, b, c){
	console.log("setMusicColor1");
	console.log(a);
	console.log(b);
	console.log(c);
	return this.setMusicColor1.overload("int", "double", "boolean").call(this, a, b,c);
	};		
	
	test.writeCharacteristic.overload("java.lang.String", "java.lang.String", "[B").implementation = function (a, b, c){
	console.log("writeCharacteristic1");
	console.log(a);
	console.log(b);
	console.log(c);
	return this.writeCharacteristic.overload("java.lang.String", "java.lang.String", "[B").call(this, a, b,c);
	};

	test.writeCharacteristic.overload("java.lang.String", "java.lang.String", "[B", "boolean").implementation = function (a, b, c, d){
	console.log("writeCharacteristic1");
	console.log(a);
	console.log(b);
	console.log(c);
	console.log(d);
	return this.writeCharacteristic.overload("java.lang.String", "java.lang.String", "[B", "boolean").call(this, a, b, c, d);
	};
	
	test.writeCharacteristic.overload("java.lang.String", "java.lang.String", "[B", "int").implementation = function (a, b, c, d){
	console.log("writeCharacteristic1");
	console.log(a);
	console.log(b);
	console.log(c);
	console.log(d);
	return this.writeCharacteristic.overload("java.lang.String", "java.lang.String", "[B", "int").call(this, a, b, c, d);
	};
	
   /*var Log = Java.use("android.util.Log");
   Log.d.overload("java.lang.String", "java.lang.String").implementation = function (a, b) {
       console.log("Log.d()");
       console.log(a.toString());
       console.log(b.toString());
       return this.d.overload("java.lang.String", "java.lang.String").call(this, a, b);
   };
   Log.v.overload("java.lang.String", "java.lang.string", "java.lang.Throwable").implementation = function (a, b, c) {
       console.log("Log.v()");
       console.log(a.toString());
       console.log(b.toString());
       return this.v.overload("java.lang.String", "java.lang.string", "java.lang.Throwable").call(this, a, b, c);
   };

   Log.i.overload("java.lang.String", "java.lang.string", "java.lang.Throwable").implementation = function (a, b, c) {
       console.log("Log.i()");
       console.log(a.toString());
       console.log(b.toString());
       return this.i.overload("java.lang.String", "java.lang.string", "java.lang.Throwable").call(this, a, b, c);
   };
   Log.e.overload("java.lang.String", "java.lang.string", "java.lang.Throwable").implementation = function (a, b, c) {
       console.log("Log.e()");
       console.log(a.toString());
       console.log(b.toString());
       return this.e.overload("java.lang.String", "java.lang.string", "java.lang.Throwable").call(this, a, b, c);
   };
   Log.w.overload("java.lang.String", "java.lang.string", "java.lang.Throwable").implementation = function (a, b, c) {
       console.log("Log.w()");
       console.log(w.toString());
       console.log(w.toString());
       return this.w.overload("java.lang.String", "java.lang.string", "java.lang.Throwable").call(this, a, b, c);
   };*/

});

 
```