# Style Guide

[Prototypes](https://xd.adobe.com/view/955933f3-9b29-4d19-4f6a-95b622faa84a-e368/)

EVERYTHING ELSE NEEDS TO BE UPDATED

## Colors

* Text Color #707070
* Text Highlight Color #EFBD88
* Highlight Box Color #EFBD88 with 18% Opacity
* BG Screen Color #F2F2F2
* Foreground Box Widget Color ##FFFFFF
* Widget Drop Shadow X 0 Y 3 B 6

```
enum Color {
    black = '#111111',
    blue = '#1972E7',
    dark = '#1D1D1D',
    darkBlue = '#103765',
    darkFont = '#1D1D1D',
    darkGrey = '#303030',
    green = '#80B328',
    lightGrey = '#EFF2F3',
    orange = '#FFC689',
    red = '#A4262C',
    white = '#FFF'
}
```

## Text

#### Title
* H1 MONTSERRAT
* **Bold** 
* CAPS 
* 20 pt
<img width="483" alt="Screen Shot 2020-04-09 at 11 33 14 AM" src="https://user-images.githubusercontent.com/43038199/78918413-03568780-7a56-11ea-90c6-f069a562efbb.png">

#### Large
* H2 Montserrat
* **Bold**
* 20 pt
<img width="325" alt="Screen Shot 2020-04-10 at 8 27 24 AM" src="https://user-images.githubusercontent.com/43038199/78994240-2b50f400-7b05-11ea-98ed-cf3427fa51bf.png">

#### Small
* H3 Montserrat
* **Bold**
* 12 pt
<img width="306" alt="Screen Shot 2020-04-10 at 8 34 31 AM" src="https://user-images.githubusercontent.com/43038199/78994608-20e32a00-7b06-11ea-8116-9451c6a85948.png">

#### Small
* **Bold**
* 12 pt
* Text Color #707070
* Text Highlight Color #EFBD88
* Highlight Box Color #EFBD88 with 18% Opacity 

<img width="334" alt="Screen Shot 2020-04-10 at 8 38 27 AM" src="https://user-images.githubusercontent.com/43038199/78994900-ca2a2000-7b06-11ea-8ad7-dd46c1a94c43.png">	

#### Regular Open Sans
* Regular
* Open Sans
* 16 pt
      
```
const textStyles = StyleSheet.create({
    large: {
        fontFamily: 'Montserrat-Black',
        fontSize: 16,
        fontWeight: '600'
    },
    medium: {
        fontFamily: 'Montserrat-Black',
        fontSize: 20,
        fontWeight: '400'
    },
    regular: {
        fontFamily: 'Montserrat-Black',
        fontSize: 16,
        fontWeight: '400'
    },
    small: {
        fontFamily: 'Montserrat-Black',
        fontSize: 14,
        fontWeight: '400'
    },
    title: {
        fontFamily: 'Montserrat-Black',
        fontSize: 20,
        fontWeight: '700'
    }
});

```

