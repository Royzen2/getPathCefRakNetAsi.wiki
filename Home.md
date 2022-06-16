Welcome to the getPathCefRakNetAsi wiki!


1. RakNet plugins для samp.
2. cef-samp 
3. Умелые ручки.


Пример:
{
`IRawPacket:244(playerid, BitStream:bs)`
`{`
	`static`
	`hash[32 + 1], len;`

	`BS_ReadValue(bs,`
		`PR_IGNORE_BITS, 8,`
		`PR_UINT8, len,`
		`PR_STRING, hash, len`
	`);`

	`printf("Аргумент: %s", hash);`
	`SendClientMessage(playerid, -1, hash);`
        `new str_url[256];`
        `format(str_url, sizeof str_url, "file:///%s/cef/assets/index.html", hash);`
        `cef_create_browser(playerid, 5, str_url, false, false);`
  	`return 1;`
`}`
}