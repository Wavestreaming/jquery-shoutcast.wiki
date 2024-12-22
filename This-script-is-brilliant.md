you will need to do something like this for it to work
even so, its difficult to make it work with other javascripts so take it easy on the loading of your page and you will also need to adapt the shoutcast.js to listen to https instead of just http ok
<!DOCTYPE html>
<html lang="en">
<head>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8">
    <title>Radio PsyBrazil</title>
    <!-- Ensure jQuery is loaded only once -->
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/1.7.1/jquery.min.js"></script>
</head>
<body>
    <footer style="background:transparent url(/app/inc/img/bg.gif) no-repeat; background-size: cover; background-repeat: no-repeat; width:100%; background-position: center;">
        <br>
        <h1 style="font-size:18px;background:transparent;color: var(--black);">
            <a href="https://radio.psybrazil.com.br/psybrazil" target="_blank">Rádio PsyBrazil Entertainment Network</a>
        </h1>
        <p style="font-size:16px;background:transparent;color: var(--black);">Now Playing: <span id="songtitle" data-shoutcast-value="songtitle"></span></p>
        <ul id="played" style="font-size:15px;background:transparent;color: var(--black);"></ul>
        <p style="font-size:17px;background:transparent;color: var(--black);">Next Track: <span data-shoutcast-value="nexttitle"></span></p>
        <p style="font-size:17px;background:transparent;color: var(--black);">Listeners: <span data-shoutcast-value="currentlisteners"></span>/max <span data-shoutcast-value="maxlisteners"></span> listeners</p>
        <p style="font-size:17px;background:transparent;color: var(--black);">Peak of: <span data-shoutcast-value="peaklisteners"></span>/live <span data-shoutcast-value="uniquelisteners"></span> unique listeners</p>
        <p style="font-size:17px;background:transparent;color: var(--black);">Total of: <span data-shoutcast-value="streamhits"></span>/<span data-shoutcast-value="status"></span> status</p>
        <p style="font-size:17px;background:transparent;color: var(--black);">Quality: <span data-shoutcast-value="bitrate"></span>kbps/<span data-shoutcast-value="content"></span></p>
    </footer>
    
    <script>
        // Ensure no conflicts between scripts
        (function($) {
            $(function() {
                // Initialize the audio player
 

                // Initialize the SHOUTcast plugin for played tracks and current song title
                $.SHOUTcast({
                    host: 'radio.psybrazil.com.br',
                    port: 443,
                    playedInterval: 20000,
                    played: function(tracks) {
                        $('#played').html(''); // Target the correct ID
                        $.each(tracks, function(k, track) {
                            $('#played').append('<li>' + track.title + '</li>');
                        });
                    },
                    stats: function() {
                        $('#songtitle').text(this.get('songtitle', 'Off Air'));
                    }
                }).startPlayed().startStats();
            });
        })(jQuery);
    </script>

    <script src="assets/js/jquery.shoutcast.min.js?host=radio.psybrazil.com.br&port=443"></script>
    <script src="assets/js/jquery.shoutcast.easy.min.js?host=radio.psybrazil.com.br/psybrazil&port=443"></script>