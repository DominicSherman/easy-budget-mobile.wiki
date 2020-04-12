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
    offBlack = '#111111',
    shockBlue = '#1972E7',
    darkNavy = '#103765',
    darkFont = '#1D1D1D',
    darkGrey = '#303030',
    brightGreen = '#80B328',
    lightGrey = '#EFF2F3',
    sunflower = '#FFC689',
    peach = '#A4262C',
    white = '#FFF'
}
```
```
// Card Shadows
.card-shadow {
    box-shadow: 0 0 0 1px rbga (0,0,0,0.06),
                           0 1px 3px 0 rgba (0,0,0,0.12),
                           0 2px 1px -1px rgba (0,0,0,0.08);
transition: box-shadow 0.28s ease-in-out;
}


.card-shadow-hover {
    box-shadow: 0 2px 2px 0 rbga (0,0,0,0.1),
                           0 3px 1px -2px rgba (0,0,0,0.08),
                           0 1px 5px  0 rgba (0,0,0,0.12);

}
```


## Text

#### Title
* H1 MONTSERRAT
* **Bold** 
* CAPS 
* 20 pt
<img width="258" alt="Screen Shot 2020-04-11 at 8 07 10 PM" src="https://user-images.githubusercontent.com/43038199/79080385-fcd84200-7cd9-11ea-8291-55410b5fd054.png">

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
        fontFamily: 'Montserrat-Bold',
        fontSize: 16,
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

