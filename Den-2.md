# Začínáme programovat

Jak již jsem zmínil včera, budeme zobrazovat aktuální prokázaný počet nakažených, počet testů, mrtvých a uzdravených.
Podívejme se tedy, kde budeme číst data. Inspiraci k aplikaci jsem našel na [Koronavirus v CR](https://koronavirusvcr.cz/). Naše aplikace bude vypadat podobně, ale bude jednodušší.
Další data najdete na oficiální stránce [ministerstva zdravotnictví](https://onemocneni-aktualne.mzcr.cz/covid-19).

Jsou [zde](https://onemocneni-aktualne.mzcr.cz/api/v1/covid-19) veřejné otevřené datové sady, které je možné využít. Pro aplikaci, kterou píšeme jsou nejvhodnější data ve formátu JSON. POkud si data rozkliknete, uvidíte, že jsou pro vás čitelná. Více se o formátu JSON dozvíte na [Wikipedii](https://cs.wikipedia.org/wiki/JavaScript_Object_Notation). Jedná se o formát, který data zapisuje do objektově orientované strukrury. 

Oficiální data jsou uložena v kolekcích dat, což pro zobrazování jednoduchého přehledu není úplně ideální.
Dále jsem našel na internetu neoficiální datovou sadu od Petra Pátka na serveru [APIFY](https://api.apify.com/v2/key-value-stores/K373S4uCFR9W1K8ei/records/LATEST?disableRedirect=true). 

`{
  "totalTested": 106845,
  "infected": 5467,
  "recovered": 301,
  "deceased": 112,
  "totalPositiveTests": [
....
`

Máme zde property (vlastnosti) s hodnotami, například property infected s hodnotou 5467 atd.

Vraťme se nyní k naší apce ve Visual Studiu a podívejme se, jakou má aplikace strukturu, zkrátka kde se co nachází. 
Soubory a složky aplikace uvidíte v okně Solution explorer (Průzkumník projektů).

![Solution explorer](http://www.svobo.eu/tutorial/solutionexplorer.png)

* CovidApp - Aplikace napsaná v Xamarin Forms
* CovidApp.Android - Aplikace pro Android, zde je vložená aplikace CovidApp a další platformě specifické úpravy pro Android
* CovidApp.iOS - Aplikace pro iOS, zde je vložená aplikace CovidApp a další platformě specifické úpravy pro iOS.

Do projektu CovidApp vytvořte novou složku (folder) a pojmenujte ho Models. Zde si budeme přidávat třidy pro data. Potřebujeme třídu, která popisuje data z datové sady, o které jsme si řekli na začátku dne. Vytvořte nový soubor CovidSummary.cs pro novou třídu CovidSummary. Teď mě napadá jedna otázka? Co je to třída?

Třída patří k základním pojmům objektového programování, kde části programu popisujeme pomocí objektů, protože se snažíme programování přiblížit reálnému světu. Proto navrhujeme objekty a ty obsahují atributy a metody. Více o objektovém programování si můžete najít v knihách a jiných tutoriálech.

` 
    public class CovidSummary
    {
        /// <summary>
        /// Tototal tested people
        /// </summary>
        public int totalTested
        {
            get;
            set;
        }

        /// <summary>
        ///Count people, which were positive tested
        /// </summary>
        public int infected
        {
            get;
            set;
        }

        /// <summary>
        ///Count people, which were recovered
        /// </summary>
        public int recovered
        {
            get;
            set;
        }

        /// <summary>
        ///Count people, which have been died.
        /// </summary>
        public int deceased
        {
            get;
            set;
        }
    }

`
