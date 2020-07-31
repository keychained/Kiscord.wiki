# Frontend Routes

The Components are structured as follows:

   * `Root`
      * `App`
         * `Greeting`
         * (main component goes here)

The following routes, defined in `App`, will render components from `NavBar`

* /
   * Greeting
* /login
   * SessionForm
* /signup
   * SessionForm
* /servers
   * ServerIndex
* /servers/:id
   * ServerComponent
* /channels/:server_id
   * ChannelIndex
* /channels/:server_id/:id
   * ChannelComponent
* /api/messages/:channel_id
   * MessageIndex
* /api/messages/:channel_id/new
   * MessageForm
* /api/messages/:message_id/edit
   * MessageForm
* /api/servers/new
   * ServerForm
* /api/servers/:id/edit
   * ServerForm
* /api/channels/:server_id/new
   * ChannelForm
* /api/channels/:server_id/:id
   * ChannelForm