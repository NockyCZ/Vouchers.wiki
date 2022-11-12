## Installation
1. Download files https://i.imgur.com/nF5Jxvt.png
2. Upload **Vouchers.smx**, **vouchers.phrases.txt** and **vouchers_messages.phrases.txt**
3. Add and configure custom messages in `vouchers_messages.phrases.txt`
4. To `addons/sourcemod/configs/databases.cfg` you need to add:
```css
"Vouchers"
{
    "driver"        "mysql"
    "host"            "host"
    "database"        "db"
    "user"            "user"
    "pass"            "pass"
}
```
5. Restart server or change map
6. Configure cvars generated in the new file at *cfg/sourcemod/vouchers.cfg*

## Convars
*cfg/sourcemod/Vouchers.cfg*
<br>`vouchers_attempts` - Number of attempts to enter a voucher before obtaining a block (0 - Disabled)
<br>`vouchers_block_time` - How many minutes will the player be blocked if they enter incorrect vouchers

## Commands
`sm_voucher` (alias: vouchers;code;codes) - Opens menu with selections
<br>`sm_voucher <code>` - Voucher usage
<br>`sm_voucher_gen "<translation_message>" <voucher_use_count> <voucher_lifetime>` - Generate random voucher with parameters
<br>`sm_voucher_add <code> "<translation_message>" <voucher_use_count> <voucher_lifetime>` - Create specific voucher with parameters
<br>`sm_voucher_cmds <code> "<commands>"` - Add commands to voucher usage
<br>`sm_voucher_del <code>` - Delete voucher
<br>`sm_voucher_unblock <steamid>` - Unblocking the player from using the voucher command

#### Parameters
- **code** - voucher/code
- **translation_message** - message from translation file (vouchers_messages.phrases.txt), this message will be sent after player uses the voucher (none - disable)
- **voucher_use_count** - number of voucher uses (0 - unlimited)
- **voucher_lifetime** - voucher lifetime (in minutes | 0 - forever)
- **commands** - commands that the server sends after player uses the voucher (commands must be separated with `;` Example: `sm_slap userid;sm_blind @t;sm_beacon @ct`)
- **steamid** - player's steamid

#### Available variables
After player uses the voucher so server send specific commands,<br>commands can contain these variables:
- steamid32
- steamid64
- userid
- username

Example usage: `sm_voucher_cmds TESTVOUCHER "sm_beacon username"`
<br>and if player with name "Nocky" uses the voucher: TESTVOUCHER so server send command: sm_beacon Nocky

## Creating vouchers (Examples)
1. A voucher after using which all CTs will get a blind and all Ts will get a freeze
<br>`sm_voucher_add BLINDFREEZE "CUSTOM_PHRASE" 1 10`
<br>`sm_voucher_cmds BLINDFREEZE "sm_blind @ct;sm_freeze @t"`
<br>https://i.imgur.com/QCN7TKR.png - Commands in console
<br>https://i.imgur.com/4ysPwF9.png - Translation message

2. A voucher after usage player get 50 credits for Store ([Zephyrus Store](https://forums.alliedmods.net/showthread.php?t=276677))
<br>`sm_voucher_add FREECREDITS "CUSTOM_PHRASE" 5 60`
<br>`sm_voucher_cmds FREECREDITS "sm_givecredits userid 50"`

3. A voucher after usage player get VIP for 1 month ([tVip by Totenfluch](https://forums.alliedmods.net/showthread.php?t=292183))
<br>Ingame video tutorial -> https://youtu.be/vP1KZrh_42o