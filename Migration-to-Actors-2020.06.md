This is a guide to help you migrate to the new version of Actors (2020.06 and later). Please note that it may be incomplete. If you didn't find something then feel free to ask on the [Discord](https://discord.com/invite/Szv4eTA) server.

### Architecture differences

The old version of Actors was built around the service locator, Toolbox. It provided all the API related to the global game state. It's a simple approach but doesn't play well when your game has several states that could work together. This naturally leads to bad multi-scene support. 

The new version of Actors was designed around having independent game states called layers. You can have one or two or how many you like layers working at once and they treat each other nicely. Of course, everything has its price and the price is that your API becomes layer-specific and you have to somehow provide the layer info to your code.

### Starters -> Layers
