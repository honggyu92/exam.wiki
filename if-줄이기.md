```
	public static final String
		toFullAddress(String name, String street1, String street2, String city, String state, String postalCode, String country) {
	
		if (isBlank(state)) {
			
			if (isBlank(street2)) {
				return city;
			}
			
			return street2 + ", " + city;
			
		} else if (isBlank(street2)) {
			
			if (isBlank(city)) {
				return state;
			}
			
			return city + ", " + state;
		}
		
		return street2 + ", " + city + ", " + state;
	}
	
```