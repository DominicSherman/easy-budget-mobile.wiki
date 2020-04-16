# Style Guide

[Prototypes](https://xd.adobe.com/view/955933f3-9b29-4d19-4f6a-95b622faa84a-e368/grid)

## Colors

```
export enum Color {
    backgroundBlue = '#E4F0FE',
    backgroundBlueDark = '#398FFF',
    brightGreen = '#6AD69B',
    dark = '#1D1D1D',
    darkGrey = '#303030',
    darkNavy = '#103765',
    disabledGrey = '#D2D6D8',
    green = '#80B328',
    grey = '#707070',
    lightGreen = '#42D885',
    lightGrey = '#EFF2F3',
    mediumGrey = '#9D9D9D',
    offBlack = '#111111',
    peach = '#EB4F56',
    salmon = '#F1828F',
    selectedBlue = '#1972E7',
    shockBlue = '#1972E7',
    sunflower = '#FBCA5E',
    white = '#FFF'
}
```

## Theme

```
[Mode.DARK]: {
    [Theme.BLUE]: {
        backgroundColor: Color.backgroundBlueDark,
        textColor: Color.white
    }
},
[Mode.LIGHT]: {
    [Theme.BLUE]: {
       backgroundColor: Color.backgroundBlue,         
       textColor: Color.selectedBlue
    }
}
```

## Shadows
```
.card-shadow {
   box-shadow: 0 0 0 1px rbga (0,0,0,0.06), 0 1px 3px 0 rgba (0,0,0,0.12), 0 2px 1px -1px rgba (0,0,0,0.08);
   transition: box-shadow 0.28s ease-in-out;
}


.card-shadow-hover {
   box-shadow: 0 2px 2px 0 rbga (0,0,0,0.1), 0 3px 1px -2px rgba (0,0,0,0.08), 0 1px 5px  0 rgba (0,0,0,0.12);
}
```

## Text
```
export const textStyles = StyleSheet.create({
    large: {
        fontFamily: 'Montserrat-Bold',
        fontSize: 20
    },
    regular: {
        fontFamily: 'OpenSans-Regular',
        fontSize: 16,
        fontWeight: '400'
    },
    regularMontserrat: {
        fontFamily: 'Montserrat-Black',
        fontSize: 16,
        fontWeight: '400'
    },
    small: {
        fontFamily: 'OpenSans-Regular',
        fontSize: 14,
        fontWeight: '400'
    },
    tiny: {
        fontFamily: 'OpenSans-Regular',
        fontSize: 10,
        fontWeight: '400'
    },
    title: {
        fontFamily: 'Montserrat-Black',
        fontSize: 24,
        fontWeight: '700'
    }
});

```

