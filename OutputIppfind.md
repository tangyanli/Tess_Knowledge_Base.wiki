# On Ubuntu19.04
ippfind ! --txt printer-type --and \( --txt-pdl image/pwg-raster --or --txt-pdl image/urf \) -x echo -en '{service_uri}\t{txt_usb_MFG}\t{txt_usb_MDL}\t{txt_product}\t{txt_ty}\t{service_name}\t{txt_pdl}\n' \;<br>
`ipp://Canon3a904f.local:631/ipp/print	Canon	iR C3020	(CNiR C3020)	Canon iR C3020	Canon iR C3020	application/octet-stream,image/urf,image/pwg-raster,image/jpeg,application/pdf`<br>
`ipp://Canon9C8532.local:631/ipp/print	Canon	iR-ADV 4545/4551 UFR II	(iR-ADV 4545/4551)	Canon iR-ADV 4545/4551	Canon iR-ADV 4545/4551	application/octet-stream,image/urf,image/jpeg,application/pdf`<br>
`ipp://CanonD2C71F.local:631/ipp/print	Canon	iR-ADV C5550/5560 FAX	(iR-ADV C5550/5560)	Canon iR-ADV C5550/5560	Canon iR-ADV C5550/5560 (4a:7a:17) (2)	application/octet-stream,image/urf,image/pwg-raster,image/jpeg,application/pdf`<br>
`ipp://CanonCB21E2.local:631/ipp/print	Canon	iR-ADV C5550/5560 PS3	(iR-ADV C5550/5560)	Canon iR-ADV C5550/5560	Canon iR-ADV C5550/5560 (cb:21:e2)	application/octet-stream,image/urf,image/pwg-raster,image/jpeg,application/pdf`<br>

tess@ubuntu:~$ ippfind ! --txt printer-type --and \( --txt-pdl image/pwg-raster --or --txt-pdl image/urf \) -x echo -en '{service_scheme}\t{service_name}\t{service_domain}\t{txt_usb_MFG}\t{txt_usb_MDL}\t{txt_product}\t{txt_ty}\t{service_name}\t{txt_pdl}\n' \;<br>
`=ipp	Canon iR C3020	local	Canon	iR C3020	(CNiR C3020)	Canon iR C3020	Canon iR C3020	application/octet-stream,image/urf,image/pwg-raster,image/jpeg,application/pdf`<br>
`=ipp	Canon iR-ADV 4545/4551	local	Canon	iR-ADV 4545/4551 UFR II	(iR-ADV 4545/4551)	Canon iR-ADV 4545/4551	Canon iR-ADV 4545/4551	application/octet-stream,image/urf,image/jpeg,application/pdf`<br>
`=ipp	Canon iR-ADV C5550/5560 (4a:7a:17) (2)	local	Canon	iR-ADV C5550/5560 FAX	(iR-ADV C5550/5560)	Canon iR-ADV C5550/5560	Canon iR-ADV C5550/5560 (4a:7a:17) (2)	application/octet-stream,image/urf,image/pwg-raster,image/jpeg,application/pdf`<br>
`=ipp	Canon iR-ADV C5550/5560 (cb:21:e2)	local	Canon	iR-ADV C5550/5560 PS3	(iR-ADV C5550/5560)	Canon iR-ADV C5550/5560	Canon iR-ADV C5550/5560 (cb:21:e2)	application/octet-stream,image/urf,image/pwg-raster,image/jpeg,application/pdf`<br>

tess@ubuntu:~$ lpinfo -v<br>
`network https`<br>
`network socket`<br>
`network http`<br>
`network lpd`<br>
`network ipp`<br>
`file cups-brf:/`<br>
`network beh`<br>
`serial serial:/dev/ttyS0?baud=115200`<br>
`direct hp`<br>
`network ipps`<br>
`direct hpfax`<br>
`network dnssd://Canon%20iR-ADV%204545%2F4551._ipp._tcp.local/?uuid=0fabc07e-30fd-391d-4bbb-00a953485c6d`<br>
`network dnssd://Canon%20iR-ADV%20C5550%2F5560%20(4a%3A7a%3A17)%20(2)._ipp._tcp.local/?uuid=fc323809-352f-3ded-4251-fd20ae61b6e0`<br>
`network dnssd://Canon%20iR-ADV%20C5550%2F5560%20(cb%3A21%3Ae2)._ipp._tcp.local/?uuid=d98c1dd4-008f-34b2-6980-0998ecf8427e`<br>
`network dnssd://Canon%20iR-ADV%20C5550%2F5560%20(cb%3A21%3Ae2)._pdl-datastream._tcp.local/?uuid=d98c1dd4-008f-34b2-6980-0998ecf8427e`<br>
`network ipp://Canon9C8532.local:631/ipp/print`<br>
`network ipp://CanonD2C71F.local:631/ipp/print`<br>
`network ipp://CanonCB21E2.local:631/ipp/print`<br>

针对MF745做了如下测试：<br>
【DNS設定】-【ホスト名】：Canoncf9d6c <br>
【mDNS設定】-【mDNS名】：Canon MF745C/746 <br>

tess@ubuntu:$ ippfind ! --txt printer-type --and \( --txt-pdl image/pwg-raster --or --txt-pdl image/urf \) -x echo -en '{service_uri}\t{txt_usb_MFG}\t{txt_usb_MDL}\t{txt_product}\t{txt_ty}\t{service_name}\t{txt_pdl}\n' \;<br>
`ipp://Canoncf9d6c.local:631/ipp/print	Canon	MF745C/746C	(CNMF745C/746C)	Canon MF745C/746C	Canon MF745C/746	application/octet-stream,image/urf,image/pwg-raster,image/jpeg,application/pdf`<br>
tess@ubuntu:~$ ippfind ! --txt printer-type --and \( --txt-pdl image/pwg-raster --or --txt-pdl image/urf \) -x echo -en '{service_scheme}\t{service_name}\t{service_domain}\t{txt_usb_MFG}\t{txt_usb_MDL}\t{txt_product}\t{txt_ty}\t{service_name}\t{txt_pdl}\n' \;<br>
`=ipp	Canon MF745C/746	local	Canon	MF745C/746C	(CNMF745C/746C)	Canon MF745C/746C	Canon MF745C/746	application/octet-stream,image/urf,image/pwg-raster,image/jpeg,application/pdf`<br>

将MF745的设置项目改为如下：<br>
【DNS設定】-【ホスト名】：Canoncf9d8c <br>
【mDNS設定】-【mDNS名】：Canon MF745C/746/Tess <br>

tess@ubuntu:~$ ippfind ! --txt printer-type --and \( --txt-pdl image/pwg-raster --or --txt-pdl image/urf \) -x echo -en '{service_uri}\t{txt_usb_MFG}\t{txt_usb_MDL}\t{txt_product}\t{txt_ty}\t{service_name}\t{txt_pdl}\n' \;<br>
`ipp://Canoncf9d8c.local:631/ipp/print	Canon	MF745C/746C	(CNMF745C/746C)	Canon MF745C/746C	Canon MF745C/746/Tess	application/octet-stream,image/urf,image/pwg-raster,image/jpeg,application/pdf`<br>

tess@ubuntu:~$ ippfind ! --txt printer-type --and \( --txt-pdl image/pwg-raster --or --txt-pdl image/urf \) -x echo -en '{service_scheme}\t{service_name}\t{service_domain}\t{txt_usb_MFG}\t{txt_usb_MDL}\t{txt_product}\t{txt_ty}\t{service_name}\t{txt_pdl}\n' \;<br>
`=ipp	Canon MF745C/746/Tess	local	Canon	MF745C/746C	(CNMF745C/746C)	Canon MF745C/746C	Canon MF745C/746/Tess	application/octet-stream,image/urf,image/pwg-raster,image/jpeg,application/pdf`<br>

# On Ubuntu20.04
tess:~/Desktop$ ippfind _printer._tcp<br>
`lpd://Canon9C8532.local:515/`<br>
`lpd://CanonD2C71F.local:515/`<br>
`lpd://ubuntu-2.local/`<br>
`lpd://ubuntu-2.local/`<br>
`lpd://0000002CFA64.local:515/auto`<br>
`lpd://PRO521.local:515/auto`<br>

tess@u2004g:~/Desktop$ ippfind _http._tcp<br>
`http://axis-accc8e1c0a60.local:80/`<br>
`http://axis-accc8e1c0a85.local:80/`<br>
`http://Canon9C8532.local:80/`<br>
`http://CanonD2C71F.local:80/`<br>
`http://DS-2CD2532F-I20151219CCCH564730102.local:80/`<br>
`http://DS-2CD2532F-I20151219CCCH564730107.local:80/`<br>
`http://deb103jp64.local:35007/`<br>
`http://0000002CFA64.local:80/`<br>
`http://PRO521.local:80/`<br>

tess@u2004g:~/Desktop$ ippfind _ipp._tcp<br>
`ipp://0000002CFA64.local:631/ipp/print`<br>
`ipp://Canon9C8532.local:631/ipp/print`<br>
`ipp://CanonD2C71F.local:631/ipp/print`<br>
`ipp://ubuntu-2.local:631/printers/Canon-iPR-C660-810-910-LIPS`<br>
`ipp://ubuntu-2.local:631/printers/Canon-iPR-C710-810-910-UFR-II`<br>

tess@u2004g:~/Desktop$ ippfind _ipps._tcp<br>
`ipps://0000002CFA64.local:631/ipp/print`<br>
`ipps://PRO521.local:631/ipp/print`<br>
`ipps://Canon9C8532.local:443/ipp/print`<br>
`ipps://CanonD2C71F.local:443/ipp/print`<br>
`ipps://ubuntu-2.local:631/printers/Canon-iPR-C660-810-910-LIPS`<br>
`ipps://ubuntu-2.local:631/printers/Canon-iPR-C710-810-910-UFR-II`<br>

tess@u2004g:~/Desktop$ driverless<br>
`ipp://Canon%20MB5400%20series._ipp._tcp.local/`<br>
`ipp://Canon%20iR-ADV%204545%2F4551._ipp._tcp.local/`<br>
`ipp://Canon%20iR-ADV%20C5550%2F5560%20(4a%3A7a%3A17)%20(2)._ipp._tcp.local/`<br>

tess@u2004g:~/Desktop$ ippfind ! --txt printer-type --and \( --txt-pdl image/pwg-raster --or --txt-pdl image/urf \) -x echo -en '{service_uri}\t{txt_usb_MFG}\t{txt_usb_MDL}\t{txt_product}\t{txt_ty}\t{service_name}\t{txt_pdl}\n' \;<br>
`ipp://Canon928660.local:631/ipp/print	Canon	MF240 Series	(CNMF240 Series)	Canon MF240 Series	Canon MF240	application/octet-stream,application/pdf,image/jpeg,image/pwg-raster,image/urf`<br>
`ipp://Canon3a904f.local:631/ipp/print	Canon	iR C3020	(CNiR C3020)	Canon iR C3020	Canon iR C3020	application/octet-stream,image/urf,image/pwg-raster,image/jpeg,application/pdf`<br>
`ipp://Canon9C8532.local:631/ipp/print	Canon	iR-ADV 4545/4551 UFR II	(iR-ADV 4545/4551)	Canon iR-ADV 4545/4551	Canon iR-ADV 4545/4551	application/octet-stream,image/urf,image/jpeg,application/pdf`<br>
`ipp://CanonD2C71F.local:631/ipp/print	Canon	iR-ADV C5550/5560 FAX	(iR-ADV C5550/5560)	Canon iR-ADV C5550/5560	Canon iR-ADV C5550/5560 (4a:7a:17) (2)	application/octet-stream,image/urf,image/pwg-raster,image/jpeg,application/pdf`<br>
`ipp://CanonCB21E2.local:631/ipp/print	Canon	iR-ADV C5550/5560 PS3	(iR-ADV C5550/5560)	Canon iR-ADV C5550/5560	Canon iR-ADV C5550/5560 (cb:21:e2)	application/octet-stream,image/urf,image/pwg-raster,image/jpeg,application/pdf`<br>

tess@u2004g:~/Desktop$ ippfind ! --txt printer-type --and \( --txt-pdl image/pwg-raster --or --txt-pdl image/urf \) -x echo -en '{service_scheme}\t{service_name}\t{service_domain}\t{txt_usb_MFG}\t{txt_usb_MDL}\t{txt_product}\t{txt_ty}\t{service_name}\t{txt_pdl}\n' \;<br>`=ipp	Canon MF240	local	Canon	MF240 Series	(CNMF240 Series)	Canon MF240 Series	Canon MF240	application/octet-stream,application/pdf,image/jpeg,image/pwg-raster,image/urf`<br>
`=ipp	Canon iR C3020	local	Canon	iR C3020	(CNiR C3020)	Canon iR C3020	Canon iR C3020	application/octet-stream,image/urf,image/pwg-raster,image/jpeg,application/pdf`<br>
`=ipp	Canon iR-ADV 4545/4551	local	Canon	iR-ADV 4545/4551 UFR II	(iR-ADV 4545/4551)	Canon iR-ADV 4545/4551	Canon iR-ADV 4545/4551	application/octet-stream,image/urf,image/jpeg,application/pdf`<br>
`=ipp	Canon iR-ADV C5550/5560 (4a:7a:17) (2)	local	Canon	iR-ADV C5550/5560 FAX	(iR-ADV C5550/5560)	Canon iR-ADV C5550/5560	Canon iR-ADV C5550/5560 (4a:7a:17) (2)	application/octet-stream,image/urf,image/pwg-raster,image/jpeg,application/pdf`<br>
`=ipp	Canon iR-ADV C5550/5560 (cb:21:e2)	local	Canon	iR-ADV C5550/5560 PS3	(iR-ADV C5550/5560)	Canon iR-ADV C5550/5560	Canon iR-ADV C5550/5560 (cb:21:e2)	application/octet-stream,image/urf,image/pwg-raster,image/jpeg,application/pdf`<br>

tess@u2004g:~/Desktop$ lpinfo -v<br>
`network beh`<br>
`network ipps`<br>
`network ipp`<br>
`network https`<br>
`network http`<br>
`file cups-brf:/`<br>
`network lpd`<br>
`network socket`<br>
`direct hp`<br>
`direct hpfax`<br>
`network dnssd://Canon%20MF240._ipp._tcp.local/?uuid=01c80000-fe7f-11de-8a39-84ba3b928660`<br>
`network dnssd://Canon%20iR-ADV%204545%2F4551._ipp._tcp.local/?uuid=0fabc07e-30fd-391d-4bbb-00a953485c6d`<br>
`network dnssd://Canon%20iR-ADV%20C5550%2F5560%20(4a%3A7a%3A17)%20(2)._ipp._tcp.local/?uuid=fc323809-352f-3ded-4251-fd20ae61b6e0`<br>
`network dnssd://Canon%20iR-ADV%20C5550%2F5560%20(cb%3A21%3Ae2)._ipp._tcp.local/?uuid=d98c1dd4-008f-34b2-6980-0998ecf8427e`<br>
`network ipp://Canon%20MF240._ipp._tcp.local/`<br>
`network ipp://Canon%20iR-ADV%204545%2F4551._ipp._tcp.local/`<br>
`network ipp://Canon%20iR-ADV%20C5550%2F5560%20(4a%3A7a%3A17)%20(2)._ipp._tcp.local/`<br>
`network ipp://Canon%20iR-ADV%20C5550%2F5560%20(cb%3A21%3Ae2)._ipp._tcp.local/`<br>

注意：
1. 在打印机上关闭mDNS协议后，Ubuntu19.04 & Ubuntu20.04都无法获得该打印机的ipp信息。
2. Ubuntu19.04 driverless的输出为 host-name-based URI，Unbutu20.04 driverless的输出为 host-name-based URI，可以通过调用cupsBackendDeviceURI（）来转换。