# Style Guide

[Light Mode Prototypes](https://xd.adobe.com/view/955933f3-9b29-4d19-4f6a-95b622faa84a-e368/)

[Dark Mode Prototypes](https://xd.adobe.com/view/8bf34b19-a2d3-490f-5d8c-be6d8c0ae52e-fdc2/)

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
    blueBonnet = '#1972E7',
    darkNavy = '#103765',
    darkFont = '#1D1D1D',
    darkGrey = '#303030',
    brightGreen = '#80B328',
    lightGrey = '#EFF2F3',
    sunflower = '#FFC689',
    peach = '#A4262C',
    white = '#FFF'
    faintGrey = '#9D9D9D'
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
```
const textStyles = StyleSheet.create({    
    large-caps: {
        fontFamily: 'Montserrat-Bold',
        fontSize: 20,
        },

    large-white: {
        fontFamily: 'Montserrat-Bold',
        fontSize: 20,
        },

    large: {
        fontFamily: 'Montserrat-Bold',
        fontSize: 16,
        },

    medium: {
        fontFamily: 'Montserrat-Black',
        fontSize: 20,
       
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

