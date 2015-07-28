	http.page_start("Page 1")
	http.request_batch({
		{"GET", "http://billownet.info:3000/app/views/pages/signup.html", auto_decompress=true}
	})

	http.request_batch({
		{"GET", "http://billownet.info:3000/favicon.ico", auto_decompress=true},
		{"GET", "http://billownet.info:3000/assets/css/login.css", auto_decompress=true},
		{"GET", "http://maxcdn.bootstrapcdn.com/bootstrap/3.3.5/css/bootstrap.min.css", auto_decompress=true},
		{"GET", "http://ssl.gstatic.com/accounts/ui/avatar_2x.png", headers={["X-Client-Data"]="CIS2yQEIpbbJAQiptskBCP2VygEIn5fKAQ=="}, auto_decompress=true},
		{"GET", "http://maxcdn.bootstrapcdn.com/bootstrap/3.3.5/fonts/glyphicons-halflings-regular.woff2", auto_decompress=true}
	})

	http.request_batch({
		{"POST", "http://billownet.info:3000/api/user/register", headers={["Content-Type"]="application/json;charset=UTF-8"}, data="{\"netlinkid\":\"loadimpact_" .. client.get_id() .. "\",\"password\":\"node\",\"firstname\":\"Test\",\"lastname\":\"User\",\"studentid\":\"V0001\",\"usertype\":\"student\",\"department\":\"Engineering\",\"role\":\"user\"}", auto_decompress=true}
	})

	http.page_end("Page 1")

	client.sleep(1)

	http.page_start("Page 2")
	http.request_batch({
		{"GET", "http://billownet.info:3000/", auto_decompress=true}
	})

	http.request_batch({
		{"GET", "http://billownet.info:3000/assets/css/style.css", auto_decompress=true},
		{"GET", "http://billownet.info:3000/assets/css/bootstrap.css", auto_decompress=true},
		{"GET", "http://billownet.info:3000/assets/css/ngDialog.css", auto_decompress=true},
		{"GET", "http://code.angularjs.org/1.2.13/angular-cookies.js", auto_decompress=true},
		{"GET", "https://rawgithub.com/gsklee/ngStorage/master/ngStorage.js", auto_decompress=true},
		{"GET", "http://billownet.info:3000/assets/js/ngDialog.js", auto_decompress=true},
		{"GET", "http://billownet.info:3000/app/app.js", auto_decompress=true},
		{"GET", "http://billownet.info:3000/app/app.routes.js", auto_decompress=true},
		{"GET", "http://billownet.info:3000/app/controllers/navbarController.js", auto_decompress=true},
		{"GET", "http://billownet.info:3000/app/controllers/homeController.js", auto_decompress=true},
		{"GET", "http://billownet.info:3000/app/controllers/aboutController.js", auto_decompress=true},
		{"GET", "http://billownet.info:3000/app/controllers/loginController.js", auto_decompress=true},
		{"GET", "http://billownet.info:3000/app/controllers/signupController.js", auto_decompress=true},
		{"GET", "http://billownet.info:3000/app/controllers/profileController.js", auto_decompress=true},
		{"GET", "http://billownet.info:3000/app/controllers/bookingsController.js", auto_decompress=true},
		{"GET", "http://billownet.info:3000/assets/js/bootstrap.js", auto_decompress=true},
		{"GET", "http://billownet.info:3000/assets/fonts/glyphicons-halflings-regular.woff2", auto_decompress=true},
		{"GET", "http://billownet.info:3000/app/views/pages/home.html", auto_decompress=true},
		{"GET", "http://billownet.info:3000/assets/css/normalize.css", auto_decompress=true},
		{"GET", "http://billownet.info:3000/assets/css/demo.css", auto_decompress=true},
		{"GET", "http://billownet.info:3000/assets/css/component.css", auto_decompress=true},
		{"GET", "http://billownet.info:3000/assets/css/bootstrap.css", auto_decompress=true},
		{"GET", "http://billownet.info:3000/assets/css/1.css", auto_decompress=true},
		{"GET", "http://cdnjs.cloudflare.com/ajax/libs/twitter-bootstrap/3.1.0/fonts/glyphicons-halflings-regular.woff", auto_decompress=true},
		{"GET", "http://billownet.info:3000/api/booking/byroom/1/1438095600000", auto_decompress=true},
		{"GET", "http://billownet.info:3000/api/booking/byroom/2/1438095600000", auto_decompress=true},
		{"GET", "http://billownet.info:3000/api/booking/byroom/3/1438095600000", auto_decompress=true},
		{"GET", "http://billownet.info:3000/api/booking/byroom/4/1438095600000", auto_decompress=true},
		{"GET", "http://billownet.info:3000/api/booking/byroom/5/1438095600000", auto_decompress=true},
		{"GET", "http://billownet.info:3000/api/booking/byroom/6/1438095600000", auto_decompress=true},
		{"GET", "http://billownet.info:3000/api/booking/byroom/7/1438095600000", auto_decompress=true},
		{"GET", "http://billownet.info:3000/api/booking/byroom/8/1438095600000", auto_decompress=true},
		{"GET", "http://billownet.info:3000/api/booking/byroom/9/1438095600000", auto_decompress=true},
		{"GET", "http://billownet.info:3000/api/booking/byroom/10/1438095600000", auto_decompress=true}
	})

	http.request_batch({
		{"GET", "http://billownet.info:3000/assets/images/bg-img.jpg", auto_decompress=true},
		{"GET", "http://billownet.info:3000/assets/fonts/glyphicons-halflings-regular.woff2", auto_decompress=true}
	})

	http.page_end("Page 2")

	client.sleep(math.random(20, 40))