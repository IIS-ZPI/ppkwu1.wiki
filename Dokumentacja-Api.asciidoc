GetMultiCurrencyDateRange (List<string> CurrencyIds, DateTime? dateFrom, DateTime? dateTill)
parametry:
{
	"CurrencyIds" :
		[
			{"currencyId"},
			{"currencyId"},
			{"currencyId"},
		],
	"dateFrom": "2014-01-31",
	"dateTill": "2014-02-01"
}


wynik:
[
    {
		"kursMin": "2.34",
		"kursMax": "2.34",
		"kursAvg": "2.34",
        "walutaId": "USD",
        "kursy": [
			{
				"data" : "2014-01-31",
				"kurs": "3.52"
			},
			{
				"data" : "2014-02-01",
				"kurs": "3.90"
			},
		]
	},
	{
		"kursMin": "2.34",
		"kursMax": "2.34",
		"kursAvg": "2.34",
		"walutaId": "EU",
		"kursy": [
			{
				"data" : "2014-01-31",
				"kurs": "4.01"
			},
			{
				"data" : "2014-02-01",
				"kurs": "4.23"
			},
	]
	}
]



GetCurrencyDateSingle (string CurrencyId, DateTime date)
parametry:
{
	"CurrencyId" :"currencyId",
	"date": "2014-01-31",
}

wynik:
    {
		"kurs": "2.34",
		"data" : "2014-01-31",
	}
]

GetMultiCurrencyDateSingle (List<string> CurrencyIds, DateTime date)
parametry:
{
	"CurrencyIds" : {
		"currencyId" : "USD",
		"currencyId" : "PLN",
	},
	"date": "2014-01-31",
}

wynik:
    {
		"data" : "2014-01-31",
		"kursy": {
		[
			{
				"walutaId": "USD",
				"kurs": "2.55"
			},			{
				"walutaId": "PLN",
				"kurs": "1"
			}
		]
		
		}

	}

	
FindDaysValueIsEqual (string value, string currencyId)
parametry:
{
	"value": "4.05",
	"currencyId" : "USD",
}

wynik:
{
	"walutaId": "USD",
	"datay" : [
		{"2014-01-31"},
		{"2014-02-05"},
		{"2014-02-06"},
		]
}

FindDaysValueIsLessThan (string value, string currencyId)
parametry:
{
	"value": "4.05",
	"currencyId" : "USD",
}

wynik:
{
	"walutaId": "USD",
	"datay" : [
		{"2014-01-31"},
		{"2014-02-05"},
		{"2014-02-06"},
		]
}

FindDaysValueIsMoreThan (string value, string currencyId)
parametry:
{
	"value": "4.05",
	"currencyId" : "USD",
}

wynik:
{
	"walutaId": "USD",
	"datay" : [
		{"2014-01-31"},
		{"2014-02-05"},
		{"2014-02-06"},
		]
}


GetCurrenciesList()
wynik:
{
	"waluta": "USD",
	"waluta": "FNK",
	"waluta": "EU"
}
	





