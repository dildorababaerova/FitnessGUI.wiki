[#Alkutoimet
Sovelluksen käyttöliitymä tehdään Qt6- työkaluilla. Niiden asennusta varten tehdään Python virtuaaliympäristö. Sen pitää käyttää Python versiota 3.9, uudempia versiota ei ole tuettu PyQt6- kirjastoa käytettäessä.
#Virtuaaliympärostön luominen
Virtuaaliympärostön luominen vaatii PowerShell- skrpitien suoritusoikeudet Visual Studio Codea käytettäessä. Ne annetaan PowerShell-ikkunassa, joka on avattava järjestelmävalvojana. Oikeus annetaan seuraavasti 
`Set-ExecutionPolicy -ExecutionPolicy RemoteSigned` ()komento tarvitsee antaa vain kerran).
Virtuaaliympäristö luodaan Visual Studio PowerShell Terminaali-ikkunassa komennolla:
`python -m venv venv` joka luo projektin hakemistoon alihakemiston `venv`, jonne tarvittavat ulkoiset kirjastot ladataan. Virtuaaliympäristö aktivoidaan luomisen jälkeen `venv\Scripts` - hakemistosta löytyvän `Activate.ps1`-skriptin avulla. Terminaalissa voi antaa Skripts-kansiossa komennon `.\Activate`, jollin virtuaaliympäristö on aktiivinen.Tämän lisäksi kannattaa tarkistaa, mitä Pythin-tulkkia VS Code käyttää.


## PyQt6-kirjastojen asennus
PyQt6 on työpöytäsovellusten luomiseen tarkoitettu kirjasto, joka hyödyntää Qt Desinger -ohjelmalla piirrettyjä käyttöliittymiä. Varsinaisten kirjasto asennetaan komennolla `pip isntall PyQt6` ja työkalut `pip install pyqt6-tools`
Varsinainen kirjasto
Lib\site-packages\qt6_applications\Qt\bin\designer.exe

](https://github.com/TiViOpetus/FitnessGUI.wiki.git)