:bangbang: *BETA*

# REST/JSON-APIs

Test API documentations are found at [Swagger-documentation](https://meri.digitraffic.fi/api/v1/metadata/documentation/swagger-ui.html)

Both metadataa and dataa is updated in realtime.

# WebSocket-APIs

Vessels locations can be listened with WebSocket-APIs:

Listening all vessels
> ws://meri-test.digitraffic.fi/api/v1/plain-websockets/locations

Listening one vessel with mmsi
> ws://localhost:9001/api/v1/plain-websockets/locations/{mmsi}

Simple JavaScript WebSocket client
```
<html>
<head>
    <title>Testiclient for vessel locations</title>
    <script type="text/javascript" src="https://ajax.googleapis.com/ajax/libs/jquery/2.2.0/jquery.min.js" ></script>
    <script type="text/javascript" src="https://cdnjs.cloudflare.com/ajax/libs/sockjs-client/1.0.3/sockjs.min.js"></script>
    <script type="text/javascript" src="https://cdnjs.cloudflare.com/ajax/libs/stomp.js/2.3.3/stomp.min.js"></script>

    <script>
        var lines = [];

        function connect() {
            console.log('trying to connect...');
            var socket = new WebSocket('ws://meri-test.digitraffic.fi/api/v1/plain-websockets/locations');
            console.info('Socket is ' + socket.readyState);
            socket.onopen = function (event) {
                console.info('Socket is open');
            }
            socket.onmessage = function(message) {
                addMessage(JSON.parse(message.data));
                updateList();
            };
        }

        function addMessage(message) {
            var text = convert(message);

            if (lines.length > 100) {
                lines.shift();
            }

            lines.push(text);
        }

        function updateList() {
            $(".locations").html(lines.join('<br/>'));
        }

        function convert(message) {
            if (typeof message.attributes !== 'undefined' && typeof message.attributes.mmsi !== 'undefined') {
                return 'mmsi: ' + message.attributes.mmsi + ':\t ' + JSON.stringify(message);
            }
        }

        connect();
    </script>
</head>
<body>
    Vessel locations:
    <div class="locations" />
</body>
</html>
```