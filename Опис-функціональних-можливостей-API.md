Даний документ описує функціональні можливості kiwi.com flights search API.
Для реалізації основного пошуку необхідні наступні дані fly_from та date_from інші дані не є необхідними та можуть бути введені за бажанням користувача.
За допомогою GET https://api.skypicker.com/flights можна отримати наступні параметри:
1. to_type – тип місця відправлення(аеропорт/місто).
2. currency – валюта, в якій буде відображена ціна.
3.fly_duration – тривалість перльоту.
4. price – ціна перельоту.
5. id – індефікаційний номер місця прибуття/відправлення та ін.
6. country_to – країна призначення.
Повний перелік доступних параметрів можна отримати за посиланням https://docs.kiwi.com/#flights-flights-get.
Даний документ описує функціональні можливості Booking.com API.
За допомогою Booking.com API можна отрмати набір даних по окремо взятому населенному пункту, зокрема всі доступні пропозиції розміщення та ціни. Окрім того, завдяки рейтингу можна виділити найрелевантніші пропозиції на обраний користувачем період. Дані можна отриматим за допомогою GetHotels, GetHotelTranslations, GetHotelDescriptionTranslations, GetHotelDescriptionPhotos, GetHotelFacilities, GetHotelPhotos, GetPolicies, GetRooms, GetRoomTranslations, GetRoomFacilities, GetRoomPhotos, GetDistrictHotels, GetRegionHotels та інші.
Повний перелік можна отримати за посиланням https://developers.booking.com/api/commercial/index.html?version=2.4&page_url=migration-guide.
Всі дані будуть отримані у форматі json.
