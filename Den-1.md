# Přivítání

Ahoj, vítejte u mého prvního tutoriálu, ve kterém si vytvoříme naši první multiplatformní aplikaci v Xamarin Forms.
K vztvoření tohoto tutoriálu jsem se inspiroval u organizace Czechitas, která vydala se online tutoriál:
[Zůstaň doma a naprogramuj si hru](https://www.czechitas.cz/ZustanDoma1). A jelikož mám hodně rád multiplatformní aplikace a framework Xamarin, rozhodl jsem se přispět také svojí maličkostí do vzdělávání sebe i ostatních. Protože jediné co by se mělo v dnešní době šířit, je vzdělání, nikoliv však viry.

Co budeme programovat? Právě se nacházíme v těžkém období, kdy bojujeme s viry, uděláme si aplikaci na sledování počtu nakažených koronavirem. K dnešnímu dni jsem žádnou takovou aplikaci pro android nenašel.

![Covid-19](http://www.svobo.eu/tutorial/picture1.jpg)

Já jsem se k programování v Xamarinu dostal v roce 2016, když jsem pracoval ve společnosti Diebold Nixdorf, kde jsem vyvynul aplikaci na tvorbu inventur v Xamarin Forms. A protože v dnešní době jsou technologie opravdu dostupné pro každého, můžete si i vy vytvořit svoji aplikaci pro Android a iOS také vy ještě dnes :).

Nejprve si řekněme, co budeme potřebovat za programátorské nástroje: [Visual Studio](https://visualstudio.microsoft.com/cs/vs/community/). Tento nástroj si můžete nainstalovat v komunitní verzi pro studijní účely a v případě, že se programováním ve visual studiu neživíte. Já se živím jako programátor Java, tak snad to nebude také problém, že využiji tuto komunitní verzi pro tvorbu tohoto tutoriálu.

Instalace vývojového prostředí by měla být snadná a intuitivní, dejte si pouze pozor na to, zda máte dostatek prostoru 
na disku svého počítače. Další věc, na kterou je třeba si dát pozor, je volba instalovaných součástí. My budeme potřebovat součást pro vývoj mobilních aplikací v [.NET Xamarin](https://docs.microsoft.com/cs-cz/xamarin/get-started/installation/windows) - na obrázku znázorněné jako modré X. Na konci instalace součásti Xamarinu vás instalátor vyzve k instalaci tzv. Android SDk a nabídne vám poslední verzi 29. Tak ji nainstalujte.

Věřím, že jste neměli problém z instalací, pokud ano napište mi na email misak.svobo@gmail.com.

Nyní se můžeme pustit do vytvoření nové aplikace a vydat se vstříc novým dobrodružstvím. 

Dnešní práci můžeme zakončit vytvořením nového projektu ve Visual Studiu a přeložením. Z menu File zvolíme volbu New.
V dialogovém okně bychom měli mít na výběr Mobile App (Xamarin Forms) a klikneme na tlačítko Next.
![vytvořit nový projekt](http://www.svobo.eu/tutorial/createproject.png)
Pojmenujeme si nový projekt: CovidApp
![vytvořit nový projekt](http://www.svobo.eu/tutorial/nameproject.png)

a klikneme na tlačítko Create. Nakonec si vybereme šablonu nové aplikace, pro nás je vhodná šablona Shell. Po stisknutí tlačítka Ok nám Visual Studio vytvoří kostru aplikace, ze které budeme vycházet.
![vytvořit nový projekt](http://www.svobo.eu/tutorial/shellproject.png)

To by pro dnešní den bylo skoro vše, jen bych chtěl vidět, co moje nová aplikace dělá. A to myslím nebudu sám. Pojďme si ještě aplikaci přeložit a spustit. Na přeložení aplikace vyberte z menu Build volbu Build solution. Celá operace by měla skončit úspěšně - Rebuild all succeeded.

A teď ještě chceme výsledek vidět, samozřejmě. Máme v zásadě dvě možnosti: spuštění v emulátoru a spuštění ve vašem telefonu. 

1. Emulátor
Pokud chcete používat emulátor, tak si jej musíte nejdříve vytvořit. Obecně použití emulátoru doporučuji v případě, že máte výkonější počítač s procesorem, který má podporu virtualizace. 
![Nový emulátor](http://www.svobo.eu/tutorial/newdevice.png)
Potvrďte vytvoření emulátoru. Nyní se emulátor přidal do seznamu a stahuje se jeho image. Po stažení image emulátoru se objeví v okně tlačítko Start.

2. Telefon

Pokud budete chtít testovat svou aplikaci na mobilním telefonu stejně jako já. Musíte nejdříve udělat dva kroky - zapnout vývojářský režim ve vašem telefonu a také povolit instalaci aplikací z neznámých zrojů.
Vývojářský režim se aktivuje tak, že v menu O telefonu, nebo zkrátka v menu kde se nachází informace o verzích systému android. Pokud 5x poklepete na menu číslo sestavení objeví se vám v menu vývojářský režim. Pak už jen v menu Vývojářské možnosti zapněte možnost Ladění USB. To nám umožní propojit telefon a naše Visual Studio pro ladění aplikace.

![Run](http://www.svobo.eu/tutorial/runphone.png)

Pokud je vše v pořádku, uvidíte svůj telefon v menu pro spuštění vedle ikonky play.

Aplikaci si můžete pustit a to je pro dnešek všechno.