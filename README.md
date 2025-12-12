# PM2 Commands Cheat Sheet (Quick Reference)

## Start / Stop / Restart
| Command | Description |
|--------|-------------|
| `pm2 start app.js` | Start an app |
| `pm2 start app.js --name myapp` | Start app with a custom name |
| `pm2 stop app` | Stop an app |
| `pm2 restart app` | Restart an app |
| `pm2 reload app` | Zero-downtime reload |
| `pm2 delete app` | Remove app from PM2 process list |

## Process Management
| Command | Description |
|--------|-------------|
| `pm2 list` | List all PM2-managed apps |
| `pm2 status` | Show app status |
| `pm2 show app` | Detailed app info |
| `pm2 describe app` | Same as show (detailed info) |

## Logs
| Command | Description |
|--------|-------------|
| `pm2 logs` | Show global logs |
| `pm2 logs app` | Show logs for specific app |
| `pm2 logs --lines 100` | Show last 100 lines |
| `pm2 flush` | Clear ALL logs |
| `pm2 reloadLogs` | Reload log files |

## Monitoring
| Command | Description |
|--------|-------------|
| `pm2 monit` | Real-time CPU & memory dashboard |
| `pm2 list` | Quick overview of running processes |

## Startup / Boot Configuration
| Command | Description |
|--------|-------------|
| `pm2 startup` | Generate startup script |
| `pm2 startup systemd` | Create systemd startup (Linux) |
| `pm2 save` | Save current process list for boot |
| `pm2 resurrect` | Restore saved processes |
| `pm2 unstartup` | Remove PM2 startup script |

## Environment & Clusters
| Command | Description |
|--------|-------------|
| `pm2 start app.js -i max` | Run in cluster mode (all CPU cores) |
| `pm2 start app.js -i 4` | Run 4 instances |
| `pm2 reload all` | Reload all apps without downtime |
| `pm2 restart all` | Restart all apps |

## Deployment (PM2 Deploy)
| Command | Description |
|--------|-------------|
| `pm2 deploy production setup` | Setup deploy structure |
| `pm2 deploy production` | Deploy latest code |
| `pm2 deploy production rollback` | Rollback to previous version |

## Misc Utilities
| Command | Description |
|--------|-------------|
| `pm2 env 0` | Show environment variables for app ID 0 |
| `pm2 id app` | Show process ID for the app |
| `pm2 pid app` | Show PID of running app |

