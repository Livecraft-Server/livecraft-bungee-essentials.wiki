#### General Commands
| Command | Usage | Permission |
| :--- | :--- | :--- |
| Reload | `/lcbreload` | `lcb.command.reload` |
| Teleport Back | `/back` | `lcb.command.back` |

#### Teleport Module
| Command | Usage | Permission |
| :--- | :--- | :--- |
| Teleport Ask | `/tpa <player>` | `lcb.command.modules.teleport.ask` |
| Teleport Here | `/tpahere <player>` | `lcb.command.modules.teleport.here` |
| Teleport Cancel | `/tpacancel` | `lcb.command.modules.teleport.cancel` |
| Teleport Deny | `/tpdeny` | `lcb.command.modules.teleport.deny` |
| Teleport Accept | `/tpaccept` | `lcb.command.modules.teleport.accept` |

#### Home Module
| Command | Usage | Permission |
| :--- | :--- | :--- |
| Set Home (Default) | `/sethome` | `lcb.command.modules.home.set` |
| Set Home (Multiple) | `/sethome <name>` | `lcb.command.modules.home.set.multiple.(amount)` or `lcb.command.modules.home.set.multiple.unlimited` |
| Delete Home | `/delhome <name>` | `lcb.command.modules.home.delete` |
| Teleport Home | `/home` or `/home <name>` | `lcb.command.modules.home.teleport` |
| List Homes | `/homes` | `lcb.command.modules.home.list` |

#### Warp Module
| Command | Usage | Permission |
| :--- | :--- | :--- |
| Set Warp | `/setwarp <name>` | `lcb.command.modules.warp.set` |
| Delete Warp | `/delwarp <name>` | `lcb.command.modules.warp.delete` |
| Teleport Warp | `/warp <name>` | `lcb.command.modules.warp.to.<name>` or `lcb.command.modules.warp.to.all` |
