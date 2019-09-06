# Documentación del código generado:
**aqui presentaremos el codigo quenerado del node-red que contiene el html con javascrit, ademas de metodos, inputs,outpust de los circuitos**

![uml](https://github.com/Cristancho98/Intermediate_project1/blob/master/Diagramas/Captura.PNG?raw=true)

[
    {
        "id": "a838f7eb.202cf8",
        "type": "tab",
        "label": "Lab1 Jhanuar",
        "disabled": false,
        "info": ""
    },
    {
        "id": "71af21b5.b6d84",
        "type": "tab",
        "label": "Lab2Jhanuarsito",
        "disabled": false,
        "info": ""
    },
    {
        "id": "246d05cf.86fd6a",
        "type": "tab",
        "label": "Lab3 Jhanuar",
        "disabled": false,
        "info": ""
    },
    {
        "id": "27e15118.78d8ce",
        "type": "tab",
        "label": "Flow 1",
        "disabled": false,
        "info": ""
    },
    {
        "id": "2e5c73e9.14963c",
        "type": "twitter-credentials",
        "z": "",
        "screen_name": "jhanuar.sanchez"
    },
    {
        "id": "44cbc3bb.9bf77c",
        "type": "ui_group",
        "z": "27e15118.78d8ce",
        "name": "Default",
        "tab": "7cb58b01.4c9154",
        "disp": true,
        "width": "6",
        "collapse": false
    },
    {
        "id": "9c3f6f71.f71d8",
        "type": "ui_tab",
        "z": "27e15118.78d8ce",
        "name": "Home",
        "icon": "dashboard",
        "disabled": false,
        "hidden": false
    },
    {
        "id": "cdbcf65c.2e1108",
        "type": "ui_group",
        "z": "27e15118.78d8ce",
        "name": "Default",
        "tab": "7cb58b01.4c9154",
        "disp": true,
        "width": "6",
        "collapse": false
    },
    {
        "id": "1f7409fc.d89a16",
        "type": "ui_tab",
        "z": "27e15118.78d8ce",
        "name": "Home",
        "icon": "dashboard",
        "disabled": false,
        "hidden": false
    },
    {
        "id": "cf51322d.52518",
        "type": "inject",
        "z": "a838f7eb.202cf8",
        "name": "Hello world inject jhanuar",
        "topic": "",
        "payload": "Hello, this is my first Node-RED application by jhanuar",
        "payloadType": "str",
        "repeat": "",
        "crontab": "",
        "once": false,
        "onceDelay": 0.1,
        "x": 210,
        "y": 140,
        "wires": [
            [
                "af462f2e.740c6"
            ]
        ]
    },
    {
        "id": "ad2da394.db7e",
        "type": "debug",
        "z": "a838f7eb.202cf8",
        "name": "translation",
        "active": true,
        "tosidebar": true,
        "console": false,
        "tostatus": false,
        "complete": "translation",
        "targetType": "msg",
        "x": 830,
        "y": 300,
        "wires": []
    },
    {
        "id": "49f7d183.23f71",
        "type": "watson-translator",
        "z": "a838f7eb.202cf8",
        "name": "",
        "action": "translate",
        "basemodel": "en-tr",
        "domain": "general",
        "srclang": "en",
        "destlang": "es",
        "password": "",
        "apikey": "",
        "custom": "",
        "domainhidden": "general",
        "srclanghidden": "en",
        "destlanghidden": "es",
        "basemodelhidden": "en-tr",
        "customhidden": "",
        "filetype": "forcedglossary",
        "trainid": "",
        "lgparams2": true,
        "neural": false,
        "default-endpoint": true,
        "service-endpoint": "https://gateway.watsonplatform.net/language-translator/api",
        "x": 670,
        "y": 200,
        "wires": [
            [
                "ad2da394.db7e"
            ]
        ]
    },
    {
        "id": "336d8740.e5b568",
        "type": "http in",
        "z": "71af21b5.b6d84",
        "name": "HTTP Hello Jhanuar",
        "url": "/hw",
        "method": "get",
        "upload": false,
        "swaggerDoc": "",
        "x": 140,
        "y": 100,
        "wires": [
            [
                "759ddc56.760ae4"
            ]
        ]
    },
    {
        "id": "e1153774.384fa8",
        "type": "http response",
        "z": "71af21b5.b6d84",
        "name": "",
        "statusCode": "",
        "headers": {},
        "x": 430,
        "y": 100,
        "wires": []
    },
    {
        "id": "759ddc56.760ae4",
        "type": "template",
        "z": "71af21b5.b6d84",
        "name": "HTML",
        "field": "payload",
        "fieldType": "msg",
        "format": "handlebars",
        "syntax": "mustache",
        "template": "<html>\n    <head>\n        <title>Hello World</title>\n    </head>\n    <body>\n        <div>Hello to Jhanuar on Node-RED</div>\n        <div id=\"id_hello\"><span>I think you are typing text in:</span>\n        &nbsp;\n        <span id=\"id_textlang\"></span></div>\n        <form id=\"id_form\">\n            <div>\n                <span>\n                    Enter your text to be processed:  \n                </span>\n                <span>\n                    <input type=\"text\" name=\"name\" id=\"id_text\"/>\n                </span>\n            </div>\n            <div>\n                <input type=\"submit\" value=\"Enter\" id=\"id_enter\"/>\n            </div>\n        </form>        \n        <script src=\"https://ajax.googleapis.com/ajax/libs/jquery/2.1.4/jquery.min.js\">\n        </script>\n        <script type=\"text/javascript\">\n            $(document).ready(function(){\n                setupPage();\n            });\n              var LANGUAGES = { 'ar' : 'Arabic',\n                    'en': 'English' ,\n                    'es': 'Spanish',\n                    'fr': 'French',\n                    'it': 'Italian',\n                    'de': 'German',\n                    'pt': 'Portuguese',\n                    'ko': 'Korean',\n                    'zh': 'Chinese'\n                  };\n            function setupPage(){\n                $('#id_hello').hide();\n                $('#id_form').submit(onSubmitClicked);\n                enterbutton();\n            }\n           \n            function langLookup(isocode) {\n                return (LANGUAGES[isocode] ? LANGUAGES[isocode] : isocode);\n            }\n         function processOK(response) {\n                console.log(response);\n                if (response.identifyresponse){\n                    $('#id_textlang').text(langLookup(response.identifyresponse));\n                } else {\n                    $('#id_textlang').text('No response received from service');\n                }\n            }\n            function processNotOK() {\n                console.log('Error Processing');\n                $('#id_textlang').text('Oops something went wrong');\n            }           \n            function invokeAjax(message) {\n                console.log('AJAX about to be invoked.');\n                console.log(message);\n                var ajaxData = {};\n                ajaxData.msgdata = message;\n                $.ajax({\n                    type: 'POST',\n                    url: 'langidentify',\n                    data: ajaxData,\n                    success: processOK,\n                    error: processNotOK\n                });\n            }\n \n            function onSubmitClicked(event){\n                $('#id_hello').show();\n                event.preventDefault();\n                var txt = $('#id_text').val();\n                invokeAjax(txt);\n            }\n            function enterbutton(){\n                $(function() {\n                    $(\"form input\").keypress(function (e) {\n                    if ((e.which && e.which == 13) || (e.keyCode && e.keyCode == 13)) {\n                        $('#id_enter').click();\n                        return false;\n                    } else {\n                        return true;\n                    }\n                });\n            });\n        }\n        </script>       \n    </body>\n</html>",
        "output": "str",
        "x": 310,
        "y": 40,
        "wires": [
            [
                "e1153774.384fa8"
            ]
        ]
    },
    {
        "id": "f9159d2d.929d",
        "type": "http in",
        "z": "71af21b5.b6d84",
        "name": "HTTP identificar lenguaje",
        "url": "/langidentify",
        "method": "post",
        "upload": false,
        "swaggerDoc": "",
        "x": 130,
        "y": 200,
        "wires": [
            [
                "80ffe081.9f3c3"
            ]
        ]
    },
    {
        "id": "65293f78.5d014",
        "type": "http response",
        "z": "71af21b5.b6d84",
        "name": "",
        "statusCode": "",
        "headers": {},
        "x": 730,
        "y": 200,
        "wires": []
    },
    {
        "id": "1db631e.9130ece",
        "type": "function",
        "z": "71af21b5.b6d84",
        "name": "Procces Output",
        "func": "msg.payload = {};\nmsg.payload.identifyresponse = \"I don’t know\";\nif (msg.lang && msg.lang.language){\n      msg.payload.identifyresponse = msg.lang.language;\n\t  }\n\nreturn msg; ",
        "outputs": 1,
        "noerr": 0,
        "x": 560,
        "y": 200,
        "wires": [
            [
                "65293f78.5d014"
            ]
        ]
    },
    {
        "id": "80ffe081.9f3c3",
        "type": "function",
        "z": "71af21b5.b6d84",
        "name": "Extract input",
        "func": "msg.payload = msg.req.body.msgdata;\nreturn msg;",
        "outputs": 1,
        "noerr": 0,
        "x": 330,
        "y": 200,
        "wires": [
            [
                "41a87881.22cf58"
            ]
        ]
    },
    {
        "id": "41a87881.22cf58",
        "type": "watson-language-translator-identify",
        "z": "71af21b5.b6d84",
        "name": "",
        "default-endpoint": true,
        "service-endpoint": "https://gateway.watsonplatform.net/language-translator/api",
        "x": 450,
        "y": 300,
        "wires": [
            [
                "1db631e.9130ece"
            ]
        ]
    },
    {
        "id": "90cf0a0e.23d1e8",
        "type": "microphone",
        "z": "246d05cf.86fd6a",
        "name": "",
        "x": 110,
        "y": 20,
        "wires": [
            [
                "74c59d19.f8f174"
            ]
        ]
    },
    {
        "id": "ba1344a3.e58688",
        "type": "play audio",
        "z": "246d05cf.86fd6a",
        "name": "",
        "voice": "",
        "x": 690,
        "y": 20,
        "wires": []
    },
    {
        "id": "35abc545.faf10a",
        "type": "watson-text-to-speech",
        "z": "246d05cf.86fd6a",
        "name": "",
        "lang": "",
        "langhidden": "",
        "langcustom": "",
        "langcustomhidden": "",
        "voice": "",
        "voicehidden": "",
        "format": "audio/wav",
        "password": "Fortalesa-200",
        "apikey": "",
        "payload-response": false,
        "default-endpoint": true,
        "service-endpoint": "https://stream.watsonplatform.net/text-to-speech/api",
        "x": 560,
        "y": 120,
        "wires": [
            [
                "8a543032.fef96"
            ]
        ]
    },
    {
        "id": "2653ed93.5fdfd2",
        "type": "watson-translator",
        "z": "246d05cf.86fd6a",
        "name": "",
        "action": "translate",
        "basemodel": "en-tr",
        "domain": "general",
        "srclang": "es",
        "destlang": "en",
        "password": "",
        "apikey": "",
        "custom": "",
        "domainhidden": "general",
        "srclanghidden": "es",
        "destlanghidden": "en",
        "basemodelhidden": "",
        "customhidden": "",
        "filetype": "forcedglossary",
        "trainid": "",
        "lgparams2": true,
        "neural": false,
        "default-endpoint": true,
        "service-endpoint": "https://gateway.watsonplatform.net/language-translator/api",
        "x": 470,
        "y": 180,
        "wires": [
            [
                "35abc545.faf10a"
            ]
        ]
    },
    {
        "id": "7399f51e.7ddd5c",
        "type": "function",
        "z": "246d05cf.86fd6a",
        "name": "Prepare to translation",
        "func": "msg.payload = msg.transcription;\nreturn msg;",
        "outputs": 1,
        "noerr": 0,
        "x": 260,
        "y": 140,
        "wires": [
            [
                "2653ed93.5fdfd2"
            ]
        ]
    },
    {
        "id": "8a543032.fef96",
        "type": "function",
        "z": "246d05cf.86fd6a",
        "name": "Prepare to audio",
        "func": "msg.payload = msg.speech;\nreturn msg;",
        "outputs": 1,
        "noerr": 0,
        "x": 590,
        "y": 60,
        "wires": [
            [
                "ba1344a3.e58688"
            ]
        ]
    },
    {
        "id": "74c59d19.f8f174",
        "type": "watson-speech-to-text",
        "z": "246d05cf.86fd6a",
        "name": "",
        "alternatives": 1,
        "speakerlabels": true,
        "smartformatting": false,
        "lang": "",
        "langhidden": "",
        "langcustom": "",
        "langcustomhidden": "",
        "custom-weight": "0.5",
        "band": "",
        "bandhidden": "",
        "keywords": "",
        "keywords-threshold": "0.5",
        "word-confidence": false,
        "password": "Fortalesa-200",
        "apikey": "",
        "payload-response": true,
        "streaming-mode": false,
        "streaming-mute": true,
        "auto-connect": false,
        "discard-listening": false,
        "disable-precheck": false,
        "default-endpoint": true,
        "service-endpoint": "https://stream.watsonplatform.net/speech-to-text/api",
        "x": 220,
        "y": 80,
        "wires": [
            [
                "7399f51e.7ddd5c"
            ]
        ]
    },
    {
        "id": "b9798897.dac648",
        "type": "inject",
        "z": "a838f7eb.202cf8",
        "name": "goodbye inject",
        "topic": "",
        "payload": "es tiempo de irme ahora",
        "payloadType": "str",
        "repeat": "",
        "crontab": "",
        "once": false,
        "onceDelay": 0.1,
        "x": 190,
        "y": 380,
        "wires": [
            [
                "5c611b03.0097c4"
            ]
        ]
    },
    {
        "id": "5c611b03.0097c4",
        "type": "link out",
        "z": "a838f7eb.202cf8",
        "name": "goodbye world inject",
        "links": [
            "65181184.2c7f3"
        ],
        "x": 460,
        "y": 360,
        "wires": []
    },
    {
        "id": "af462f2e.740c6",
        "type": "link out",
        "z": "a838f7eb.202cf8",
        "name": "hello word inject",
        "links": [
            "65181184.2c7f3"
        ],
        "x": 455,
        "y": 120,
        "wires": []
    },
    {
        "id": "65181184.2c7f3",
        "type": "link in",
        "z": "a838f7eb.202cf8",
        "name": "Translation input",
        "links": [
            "5c611b03.0097c4",
            "af462f2e.740c6"
        ],
        "x": 440,
        "y": 240,
        "wires": [
            [
                "49f7d183.23f71"
            ]
        ]
    },
    {
        "id": "d76daf1.949d25",
        "type": "rpi-gpio out",
        "z": "27e15118.78d8ce",
        "name": "LED",
        "pin": "11",
        "set": true,
        "level": "0",
        "freq": "",
        "out": "out",
        "x": 820,
        "y": 1640,
        "wires": []
    },
    {
        "id": "991e138.fba9ff",
        "type": "debug",
        "z": "27e15118.78d8ce",
        "name": "TEMP",
        "active": true,
        "tosidebar": true,
        "console": false,
        "tostatus": false,
        "complete": "payload",
        "targetType": "msg",
        "x": 400,
        "y": 1700,
        "wires": []
    },
    {
        "id": "1a6cfc3d.fd1e04",
        "type": "function",
        "z": "27e15118.78d8ce",
        "name": "CONDICIONAL",
        "func": "global.set(\"temp\",msg.payload);\nvar Temp = global.get(\"temp\");\n\nif( Temp >= 24){\n    //msg.payload = '1';\n    global.set(\"PULL\",\"1\");\n    //eturn msg;\n}\n\nif( global.get(\"PULL\") == 1){\n    msg.payload = '1';\n    global.get(\"temp\",\"0\");\n    return msg;\n}",
        "outputs": 1,
        "noerr": 0,
        "x": 630,
        "y": 1660,
        "wires": [
            [
                "d76daf1.949d25"
            ]
        ]
    },
    {
        "id": "355aac4e.1a16b4",
        "type": "ds18b20",
        "z": "27e15118.78d8ce",
        "name": "SENSOR",
        "sensorid": "28-031097943411",
        "timer": "0.01",
        "x": 170,
        "y": 1660,
        "wires": [
            [
                "991e138.fba9ff",
                "1a6cfc3d.fd1e04",
                "98594f4c.db733",
                "a61a68d9.2e6f28"
            ]
        ]
    },
    {
        "id": "474256d1.a0e008",
        "type": "rpi-gpio in",
        "z": "27e15118.78d8ce",
        "name": "PULSA",
        "pin": "12",
        "intype": "up",
        "debounce": "25",
        "read": false,
        "x": 160,
        "y": 1580,
        "wires": [
            [
                "1e9900d9.e4edaf",
                "6c49b06b.b94b6"
            ]
        ]
    },
    {
        "id": "1e9900d9.e4edaf",
        "type": "debug",
        "z": "27e15118.78d8ce",
        "name": "PULL",
        "active": false,
        "tosidebar": true,
        "console": false,
        "tostatus": false,
        "complete": "payload",
        "targetType": "msg",
        "x": 400,
        "y": 1580,
        "wires": []
    },
    {
        "id": "6c49b06b.b94b6",
        "type": "switch",
        "z": "27e15118.78d8ce",
        "name": "",
        "property": "payload",
        "propertyType": "msg",
        "rules": [
            {
                "t": "eq",
                "v": "0",
                "vt": "str"
            },
            {
                "t": "eq",
                "v": "1",
                "vt": "str"
            }
        ],
        "checkall": "true",
        "repair": false,
        "outputs": 2,
        "x": 400,
        "y": 1620,
        "wires": [
            [
                "52290642.a0f5f8"
            ],
            [
                "1a6cfc3d.fd1e04"
            ]
        ]
    },
    {
        "id": "52290642.a0f5f8",
        "type": "function",
        "z": "27e15118.78d8ce",
        "name": "COND",
        "func": "global.set(\"Temp\",msg.payload);\nglobal.set(\"PULL\",\"0\");\nvar Temp = 0;\n\nmsg.payload = 0;\nreturn msg;\n\n",
        "outputs": 1,
        "noerr": 0,
        "x": 620,
        "y": 1580,
        "wires": [
            [
                "d76daf1.949d25"
            ]
        ]
    },
    {
        "id": "98594f4c.db733",
        "type": "ui_gauge",
        "z": "27e15118.78d8ce",
        "name": "",
        "group": "73022f8f.b1e17",
        "order": 0,
        "width": 0,
        "height": 0,
        "gtype": "gage",
        "title": "TEMPERATURA",
        "label": "units",
        "format": "{{value}}",
        "min": "17",
        "max": "30",
        "colors": [
            "#00b500",
            "#e6e600",
            "#ca3838"
        ],
        "seg1": "",
        "seg2": "",
        "x": 440,
        "y": 1740,
        "wires": []
    },
    {
        "id": "a61a68d9.2e6f28",
        "type": "ui_chart",
        "z": "27e15118.78d8ce",
        "name": "",
        "group": "73022f8f.b1e17",
        "order": 1,
        "width": 0,
        "height": 0,
        "label": "TEMP",
        "chartType": "line",
        "legend": "false",
        "xformat": "HH:mm:ss",
        "interpolate": "linear",
        "nodata": "",
        "dot": false,
        "ymin": "",
        "ymax": "",
        "removeOlder": 1,
        "removeOlderPoints": "",
        "removeOlderUnit": "3600",
        "cutout": 0,
        "useOneColor": false,
        "colors": [
            "#1f77b4",
            "#aec7e8",
            "#ff7f0e",
            "#2ca02c",
            "#98df8a",
            "#d62728",
            "#ff9896",
            "#9467bd",
            "#c5b0d5"
        ],
        "useOldStyle": false,
        "outputs": 1,
        "x": 400,
        "y": 1780,
        "wires": [
            []
        ]
    },
    {
        "id": "2eb57022.bddc",
        "type": "http response",
        "z": "27e15118.78d8ce",
        "name": "ws recibe",
        "statusCode": "",
        "headers": {},
        "x": 720,
        "y": 1980,
        "wires": []
    },
    {
        "id": "444c579a.81ca18",
        "type": "template",
        "z": "27e15118.78d8ce",
        "name": "myapp",
        "field": "payload",
        "fieldType": "msg",
        "format": "handlebars",
        "syntax": "mustache",
        "template": "```hmtl
\n<!DOCTYPE HTML>\n<html>\n\n<head>\n<title> Simple Display</title>\n<meta name = \"viewport\" content = \"width=device-width, initial-scale=1\">\n</head>\n<script type = \"text/javascript\">\nvar server=window.location.hostname;\nconsole.log(\"servidor\",server);\nvar topics={};\nvar array=[];\nvar wsUriC = \"ws://\"+server+\":1880/myapp\";\nvar ws;\nvar ntemp;\nvar tipoMensaje; //indica si es un mensaje stop o el valor de temperatura\nwsConnectC();\nws.onopen = onOpen;\nws.onclose = onClose;\nws.onmessage = onMessage;\n\nfunction onOpen(){\n   console.log(\"conectado\");\n}\nfunction onClose(){\n   setTimeout(wsConnectC, 1000);\n}\nfunction onMessage(msg){\n   var obj = JSON.parse(msg.data);\n\n   tipoMensaje=msg.data;\n   console.log(msg.data);\n   if(obj.tipo!=\"stop\"){\n      ntemp= obj.mensaje;\n      array.push(obj.mensaje);\n   }\n   \n}\nfunction wsConnectC(){\n   console.log(\"conectar\", wsUriC);\n   ws=new WebSocket(wsUriC);  \n}\nfunction stopalert(){\n   var stop={\n            tipo: \"stop\",\n            mensaje: \"0\"\n        };\n   ws.send(JSON.stringify(stop));\n   \n} // fin stopalert()\nfunction mostrarTemp(){\n   var value=document.getElementById(\"lastvalue\");\n   value.innerHTML='<div id=\"lastvalue\" >'+ntemp+'</div>';\n}\nfunction tabla(){\n   var codigo=\"<caption>Datos Historicos</caption> <tr> <th>Fecha</th> <th>Hora</th> <th>Valor</th> </tr>\";\n   console.log(array); \n   for (var i = 0; i < array.length; i++) {\n\n      codigo=codigo+\"<tr> <td>+\"+mostrarhora()+ \"</td><td>\"+array[i]+\"</td></tr>\";  \n   }\n   var value=document.getElementById(\"valores\");   \n   console.log(\"html\", codigo);\n   value.innerHTML='<tr id=\"valores\">'+ codigo + '</tr>';\n}\nfunction Update(){\n   mostrarTemp();\n   tabla();\n}\nfunction mostrarhora(){ \nvar f=new Date();\ncad=f.getHours()+\":\"+f.getMinutes()+\":\"+f.getSeconds();\nreturn cad;\n}\n</script>\n<body  onunload = \"ws.disconnect;\">\n<div data-role = \"page\" id = \"one\">\n<div data-role = \"header\">\n      <h1> Pantalla de temperatura </h1>\n</div>\n<hr></hr>\n<div role = \"main\" class = \"ui-content\">\n<h2 id = \"status\">Ultimo valor tomado</h2>\n\n<div id=\"lastvalue\">{{payload}}</div>\n<br></br>\n<hr></hr>\n<h2 id = \"status\">Historial de datos</h2>\n<br></br>\n<table id=\"valores\" border=\"1\">\n\t\t<caption>Datos Historicos</caption>\n\t\t<tr>\n\t\t\t<th>Fecha</th>\n         <th>Hora</th>\n         <th>Valor</th>\n\t\t</tr>\n\t\t<tr id=\"valores\">\n\t\t\t<td>Celda 1</td>\n         <td>Celda 2</td>\n         <td>Celda 3</td>\n\t\t</tr>\n</table>\n<br></br> \n<hr></hr>\n<h2 id = \"status\">Estado Actual de la alerta</h2>\n<br></br> \n<div id=\"estadoAlerta\">\"null\"</div>\n<hr></hr>\n<input type = \"button\" value = \"Update\" onClick = \"Update()\"/>\n<input type = \"button\" value = \"Parar alerta\" onClick = \"stopalert()\"/>\n<button onclick=\"javascript:window.location='http://127.0.0.1:1880/ui/'\">cambiar de pagina</button>\n</div>\n</div>\n</body>\n\n</html>",
        "output": "str",
        "x": 490,
        "y": 2000,
        "wires": [
            [
                "2eb57022.bddc",
                "f5d5dd7d.e52d8"
            ]
        ]
    },
    {
        "id": "f742ecc.0b0401",
        "type": "http in",
        "z": "27e15118.78d8ce",
        "name": "ws in",
        "url": "hola",
        "method": "get",
        "upload": false,
        "swaggerDoc": "",
        "x": 310,
        "y": 1960,
        "wires": [
            [
                "444c579a.81ca18",
                "f986fe06.555ab"
            ]
        ]
    },
    {
        "id": "f5d5dd7d.e52d8",
        "type": "debug",
        "z": "27e15118.78d8ce",
        "name": "RESPU",
        "active": true,
        "tosidebar": true,
        "console": false,
        "tostatus": false,
        "complete": "payload",
        "targetType": "msg",
        "x": 700,
        "y": 2100,
        "wires": []
    },
    {
        "id": "f986fe06.555ab",
        "type": "function",
        "z": "27e15118.78d8ce",
        "name": "recibiendo",
        "func": "uff=JSON.parse(msg.payload)\nmsg=uff.mensaje\nreturn msg;",
        "outputs": 1,
        "noerr": 0,
        "x": 550,
        "y": 1900,
        "wires": [
            [
                "603d10d9.7c2e5"
            ]
        ]
    },
    {
        "id": "603d10d9.7c2e5",
        "type": "rpi-gpio out",
        "z": "27e15118.78d8ce",
        "name": "test",
        "pin": "7",
        "set": true,
        "level": "0",
        "freq": "",
        "out": "out",
        "x": 820,
        "y": 1860,
        "wires": []
    },
    {
        "id": "87111518.4eee48",
        "type": "rpi-gpio out",
        "z": "27e15118.78d8ce",
        "name": "LED",
        "pin": "11",
        "set": true,
        "level": "0",
        "freq": "",
        "out": "out",
        "x": 980,
        "y": 140,
        "wires": []
    },
    {```
        "id": "558f15d2.7468bc",
        "type": "debug",
        "z": "27e15118.78d8ce",
        "name": "TEMP",
        "active": true,
        "tosidebar": true,
        "console": false,
        "tostatus": false,
        "complete": "payload",
        "targetType": "msg",
        "x": 480,
        "y": 220,
        "wires": []
    },
    {
        "id": "e4e0a86d.18a338",
        "type": "function",
        "z": "27e15118.78d8ce",
        "name": "CONDICIONAL",
        "func": "global.set(\"temp\",msg.payload);\nvar Temp = global.get(\"temp\");\n\nif( Temp >= 24){\n    //msg.payload = '1';\n    global.set(\"PULL\",\"1\");\n    //eturn msg;\n}\n\nif( global.get(\"PULL\") == 1){\n    msg.payload = '1';\n    global.get(\"temp\",\"0\");\n    return msg;\n}",
        "outputs": 1,
        "noerr": 0,
        "x": 710,
        "y": 180,
        "wires": [
            [
                "87111518.4eee48"
            ]
        ]
    },
    {
        "id": "dfd206dd.9bf5c8",
        "type": "ds18b20",
        "z": "27e15118.78d8ce",
        "name": "SENSOR",
        "sensorid": "28-031097943411",
        "timer": "0.01",
        "x": 250,
        "y": 180,
        "wires": [
            [
                "558f15d2.7468bc",
                "e4e0a86d.18a338",
                "41fb2f04.10a55",
                "95f5e288.05dee",
                "5623bae5.67b0b4"
            ]
        ]
    },
    {
        "id": "33001611.3249fa",
        "type": "rpi-gpio in",
        "z": "27e15118.78d8ce",
        "name": "PULSA",
        "pin": "12",
        "intype": "up",
        "debounce": "25",
        "read": false,
        "x": 240,
        "y": 100,
        "wires": [
            [
                "b4fcc8b0.a85f68",
                "579153a1.840c4c"
            ]
        ]
    },
    {
        "id": "b4fcc8b0.a85f68",
        "type": "debug",
        "z": "27e15118.78d8ce",
        "name": "PULL",
        "active": false,
        "tosidebar": true,
        "console": false,
        "tostatus": false,
        "complete": "payload",
        "targetType": "msg",
        "x": 480,
        "y": 100,
        "wires": []
    },
    {
        "id": "579153a1.840c4c",
        "type": "switch",
        "z": "27e15118.78d8ce",
        "name": "",
        "property": "payload",
        "propertyType": "msg",
        "rules": [
            {
                "t": "eq",
                "v": "0",
                "vt": "str"
            },
            {
                "t": "eq",
                "v": "1",
                "vt": "str"
            }
        ],
        "checkall": "true",
        "repair": false,
        "outputs": 2,
        "x": 480,
        "y": 140,
        "wires": [
            [
                "97c34ce9.c5896"
            ],
            [
                "e4e0a86d.18a338"
            ]
        ]
    },
    {
        "id": "97c34ce9.c5896",
        "type": "function",
        "z": "27e15118.78d8ce",
        "name": "COND",
        "func": "global.set(\"Temp\",msg.payload);\nglobal.set(\"PULL\",\"0\");\nvar Temp = 0;\n\nmsg.payload = 0;\nreturn msg;\n\n",
        "outputs": 1,
        "noerr": 0,
        "x": 700,
        "y": 100,
        "wires": [
            [
                "87111518.4eee48"
            ]
        ]
    },
    {
        "id": "41fb2f04.10a55",
        "type": "ui_gauge",
        "z": "27e15118.78d8ce",
        "name": "",
        "group": "73022f8f.b1e17",
        "order": 0,
        "width": 0,
        "height": 0,
        "gtype": "gage",
        "title": "TEMPERATURA",
        "label": "units",
        "format": "{{value}}",
        "min": "17",
        "max": "30",
        "colors": [
            "#00b500",
            "#e6e600",
            "#ca3838"
        ],
        "seg1": "",
        "seg2": "",
        "x": 520,
        "y": 260,
        "wires": []
    },
    {
        "id": "95f5e288.05dee",
        "type": "ui_chart",
        "z": "27e15118.78d8ce",
        "name": "",
        "group": "73022f8f.b1e17",
        "order": 1,
        "width": 0,
        "height": 0,
        "label": "TEMP",
        "chartType": "line",
        "legend": "false",
        "xformat": "HH:mm:ss",
        "interpolate": "linear",
        "nodata": "",
        "dot": false,
        "ymin": "",
        "ymax": "",
        "removeOlder": 1,
        "removeOlderPoints": "",
        "removeOlderUnit": "3600",
        "cutout": 0,
        "useOneColor": false,
        "colors": [
            "#1f77b4",
            "#aec7e8",
            "#ff7f0e",
            "#2ca02c",
            "#98df8a",
            "#d62728",
            "#ff9896",
            "#9467bd",
            "#c5b0d5"
        ],
        "useOldStyle": false,
        "outputs": 1,
        "x": 480,
        "y": 300,
        "wires": [
            []
        ]
    },
    {
        "id": "e005c868.36d9c8",
        "type": "http response",
        "z": "27e15118.78d8ce",
        "name": "ws recibe",
        "statusCode": "",
        "headers": {},
        "x": 860,
        "y": 440,
        "wires": []
    },
    {
        "id": "c3b1676c.bf3d18",
        "type": "template",
        "z": "27e15118.78d8ce",
        "name": "myapp",
        "field": "payload",
        "fieldType": "msg",
        "format": "handlebars",
        "syntax": "mustache",
        "template": "<!DOCTYPE HTML>\n<html>\n\n<head>\n    <title>Simple Display</title>\n    <meta name=”viewport” content=”width=device-width, initial-scale=1″>\n    <link rel=”stylesheet” href=”https://ajax.googleapis.com/ajax/libs/jquerymobile/1.4.5/jquery.mobile.min.css”>\n        <script src=”https://ajax.googleapis.com/ajax/libs/jquery/2.1.3/jquery.min.js”> </script> <script\n        src=”https://ajax.googleapis.com/ajax/libs/jquerymobile/1.4.5/jquery.mobile.min.js”> </script> </head> <script\n        type=”text/javascript”>\n\n        var server = window.location.hostname;\n        var topics = {};\n        var wsUriC = “ws://http://127.0.0.1:1880/myapp”;\n        var ws;\n        function wsConnectC() {\n            console.log(“connect”,wsUriC);\n            ws = new WebSocket(wsUriC);\n            ws.onmessage = function(msg) {\n            var line = “”;\n            console.log(msg.data);\n            var fromPage=JSON.parse(msg.data);\n                if (fromPage.part1!=””) $(“#part1”).html(fromPage.part1); else $(“#part1”).html(“!Empty!”);\n                $(“#part2″).html(fromPage.part2+”c”);\n                }\n            ws.onopen = function() {\n                $(“#status”).html(“connected”);\n            console.log(“connected”);\n        }\n            ws.onclose = function() {\n            $(“#status”).html(“not connected”);\n            setTimeout(wsConnectC,1000);\n            }\n        }\n        function sendMessage(){\n        // send message back to page in simple JSON format\n        // example {“part1”:”Hello”,”part2”:”50”}\n        var toPage='{“mensaje”:”‘+$(“#txtMsg_1″).val()+'”,”part2″:”‘+$(“#slider_1″).val()+'”,”part3″:”3″}’;\n        ws.send(toPage);\n        } // end sendMessage\n        function otrapagina(){\n            \n        }\n        function enviar0(){\n         var toPage='{\"firstName\":\"John\", \"lastName\":\"Doe\", \"mensaje\":\"1\"}';\n        ws.send(toPage)   \n        }\n    </script> <body onload=”wsConnectC();” onunload=”ws.disconnect;”>\n    <div data-role=”page” id=”one”>\n        <div data-role=”header”>\n            <h1>Websockets Para eso</h1>\n        </div>\n        <div role=”main” class=”ui-content”>\n            <h1>historial</h1>\n            <hr />\n            <h1>resetear</h1>\n            <button onclick=\"enviar0()\">apagar</button>\n            <hr />\n            <button onclick=\"javascript:window.location='http://127.0.0.1:1880/ui/'\">cambiar de pagina</button>\n            <hr />\n        </div>\n    </div>\n    </body>\n\n</html>",
        "output": "str",
        "x": 530,
        "y": 440,
        "wires": [
            [
                "e005c868.36d9c8",
                "f3851120.9367f"
            ]
        ]
    },
    {
        "id": "a0773107.e6a8a",
        "type": "http in",
        "z": "27e15118.78d8ce",
        "name": "ws in",
        "url": "hola",
        "method": "get",
        "upload": false,
        "swaggerDoc": "",
        "x": 270,
        "y": 440,
        "wires": [
            [
                "c3b1676c.bf3d18",
                "cf75e8b3.0dd558"
            ]
        ]
    },
    {
        "id": "f3851120.9367f",
        "type": "debug",
        "z": "27e15118.78d8ce",
        "name": "RESPU",
        "active": true,
        "tosidebar": true,
        "console": false,
        "tostatus": false,
        "complete": "payload",
        "targetType": "msg",
        "x": 780,
        "y": 520,
        "wires": []
    },
    {
        "id": "cf75e8b3.0dd558",
        "type": "function",
        "z": "27e15118.78d8ce",
        "name": "recibiendo",
        "func": "uff=JSON.parse(msg.payload)\nmsg=uff.mensaje\nreturn msg;",
        "outputs": 1,
        "noerr": 0,
        "x": 490,
        "y": 540,
        "wires": [
            []
        ]
    },
    {
        "id": "5623bae5.67b0b4",
        "type": "delay",
        "z": "27e15118.78d8ce",
        "name": "",
        "pauseType": "delay",
        "timeout": "1",
        "timeoutUnits": "seconds",
        "rate": "1",
        "nbRateUnits": "1",
        "rateUnits": "second",
        "randomFirst": "1",
        "randomLast": "5",
        "randomUnits": "seconds",
        "drop": false,
        "x": 420,
        "y": 360,
        "wires": [
            [
                "4a7e051f.693eac"
            ]
        ]
    },
    {
        "id": "4a7e051f.693eac",
        "type": "function",
        "z": "27e15118.78d8ce",
        "name": "enviando",
        "func": "msg={tipo: \"temp\", data: msg.payload};\nreturn msg;",
        "outputs": 1,
        "noerr": 0,
        "x": 590,
        "y": 360,
        "wires": [
            [
                "d1c27c80.172ad"
            ]
        ]
    },
    {
        "id": "d1c27c80.172ad",
        "type": "json",
        "z": "27e15118.78d8ce",
        "name": "string to json",
        "property": "payload",
        "action": "",
        "pretty": true,
        "x": 790,
        "y": 360,
        "wires": [
            [
                "e005c868.36d9c8"
            ]
        ]
    }
]