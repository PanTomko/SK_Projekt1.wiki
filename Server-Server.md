<h1> Server Class </h1>
Primary focus of this class is to manage upcoming connections, list of witch is "connected_peers". All client are crated and started by server moment after accepting new connection. Server class works in main thread (QT gui thread).

<h2> overloaded functions </h2>
<table style="width:100%">
  <tr>
    <td>void</td>
    <td>incomingConnection( qintptr handle )</td>
  </tr>
</table>

<h2> functions </h2>
<table style="width:100%">
  <tr>
    <td>void</td>
    <td>void handleClientToken(Client* client, TOKEN token)</td>
  </tr>
  <tr>
    <td>void</td>
    <td>void start()</td>
  </tr>
</table>

<h4>incomingConnection( qintptr handle ) overload</h4>
This is overload of QTcpServer::incomingConnection where handle is socket descriptor. Here are new clients are being made and started.

<h4>void start()</h4>
Puts server in listening mode waiting for new connections.

<h4>void handleClientToken(Client* client, TOKEN token)</h4>
This functions starts on client thread after client emitting signal "tokenRecived". Depending on token server will handle them in one of : <br>
<ul>
<li>void handleToken_UPLOAD(Client* client);</li>
<li>void handleToken_DELETE(Client* client);</li>
<li>void handleToken_DOWNLOAD(Client* client);</li>
</ul>