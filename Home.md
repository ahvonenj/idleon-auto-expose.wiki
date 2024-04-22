# Notes

## Interesting objects within exposedGame object

**Some sort of "main" script container:**

`exposedGame["com.stencyl.behavior.Script"]`

**Engine within the "main" script container:**

`exposedGame["com.stencyl.behavior.Script"].engine`

**Subobject "DNSM":**

Contains a great deal of useful values - AFK, Food, Alch, Pong, Atoms, Anvil, Cauldron, ...

`exposedGame["com.stencyl.behavior.Script"].engine.getGameAttribute("DNSM")`
