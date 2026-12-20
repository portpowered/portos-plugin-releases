# Port OS Smart Home

Connect ChatGPT or Codex to your existing smart home devices from Philips, SmartThings and many others through the Port OS Smart Home plugin.

Port OS Smart Home is a cloud service that lets you and your agents work with your devices in your home, or from anywhere else in the world.

Port OS supports such functions as:

1. Turn off the lights
2. Turn on the kitchen light
3. Dim the living room lights to 30 percent
4. Make the bedroom lamp blue
5. Set the hallway light to warm white
6. Check which lights are on

You can ask for one light, a room or every light in the home. This version of the plugin works with lights. Access follows the permissions you approve, per agent, device, person and capability. Device support depends on the providers connected to your account; you link your own provider accounts. Port OS runs in the cloud, so no local server is required.

The plugin connects to `https://api.portoperatingsystem.com/mcp/typed`, which offers one tool for each light command: find lights and rooms, turn on and off, set brightness, set color and set color temperature.

## Connect

Install Port OS in the host, then connect through its OAuth flow. Sign in to Port OS with Google or a Website sign-in access key and review the permissions. Link providers through your Port OS account, completing any provider MFA there. Ask "Show my lights" to verify discovery without changing a light.

The plugin cannot read local computer files, bypass MFA or device permissions, or guarantee completion from dispatch acceptance.

[Website](https://portoperatingsystem.com/) ·
[Documentation](https://portoperatingsystem.com/docs/getting-started/) ·
[Support](https://portoperatingsystem.com/contact/) ·
[Privacy](https://portoperatingsystem.com/privacy-policy/) ·
[Terms](https://portoperatingsystem.com/terms-of-service/)
