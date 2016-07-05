## Debugging `have_selector` with pry

```
expect(body).to have_selector("input[value='#{value}']##{selector}") 
```

can be tested like this:

```
Nokogiri::HTML(body).css("input[value='#{value}']##{selector}")
```