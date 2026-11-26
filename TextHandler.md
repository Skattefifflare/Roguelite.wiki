(11/26/03:11)

- TextHandler är en statisk klass med en public static metod createTextTexture. 
- metoden returnerar ett objekt av typ Texture med den ritade texten som sin bild.
- det är lite dyrare att skapa en text-Texture än en vanlig Texture, så cacha gärna ofta använda text-Textures.

- createTextTexture använder Texture-konstruktorn new Texture(image) dvs om du vill ändra några Texture-properties måste du först
skapa texturen med createTextTexture, och sen ändra properties.