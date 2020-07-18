#### General Commands
| Command | Usage | Permission | Console? |
| :--- | :--- | :--- | :--- |
| Reload | `/lcbreload` | `lcb.command.reload` | Yes |
| Teleport Back | `/back` | `lcb.command.back` | No |

#### Teleport Module
| Command | Usage | Permission | Console? |
| :--- | :--- | :--- | :--- |
| Teleport Ask | `/tpa <player>` | `lcb.command.modules.teleport.ask` | No |
| Teleport Here | `/tpahere <player>` | `lcb.command.modules.teleport.here` | No |
| Teleport Cancel | `/tpacancel` | `lcb.command.modules.teleport.cancel` | No |
| Teleport Deny | `/tpdeny` | `lcb.command.modules.teleport.deny` | No |
| Teleport Accept | `/tpaccept` | `lcb.command.modules.teleport.accept` | No |

#### Home Module
| Command | Usage | Permission | Console? |
| :--- | :--- | :--- | :--- |
| Set Home (Default) | `/sethome` | `lcb.command.modules.home.set` | No |
| Set Home (Multiple) | `/sethome <name>` | `lcb.command.modules.home.set.multiple.(amount)` or `lcb.command.modules.home.set.multiple.unlimited` | No |
| Delete Home | `/delhome <name>` | `lcb.command.modules.home.delete` | No |
| Teleport Home | `/home` or `/home <name>` | `lcb.command.modules.home.teleport` | No |
| List Homes | `/homes` | `lcb.command.modules.home.list` | No |

#### Warp Module
| Command | Usage | Permission | Console? |
| :--- | :--- | :--- | :--- |
| Set Warp | `/setwarp <name>` | `lcb.command.modules.warp.set` | No |
| Delete Warp | `/delwarp <name>` | `lcb.command.modules.warp.delete` | Yes |
| Teleport Warp | `/warp <name>` | `lcb.command.modules.warp.to.<name>` or `lcb.command.modules.warp.to.all` | No |
