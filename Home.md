# Style Guide

[Prototypes](https://xd.adobe.com/view/955933f3-9b29-4d19-4f6a-95b622faa84a-e368/grid)

## Colors

```
export enum Color {
    backgroundBlue = '#E4F0FE',
    backgroundGreen = '#BAF1D366',
    backgroundGold = '#FBCA5E26',
    backgroundBlueDark = '#398FFF',
    backgroundRed = '#F1828F33',
    backgroundLightBlue = '#42BAE633',
    backgroundRedDark = '#F1828F',
    backgroundPurple = '#996CB029',
    brightGreen = '#6AD69B',
    dark = '#1D1D1D',
    darkGrey = '#303030',
    darkInputGrey = '#535353',
    darkNavy = '#103765',
    disabledGrey = '#D2D6D8',
    green = '#80B328',
    grey = '#707070',
    lightDarkBackground = '#363636',
    lightGreen = '#42D885',
    lightGrey = '#EFF2F3',
    mediumGrey = '#9D9D9D',
    offBlack = '#111111',
    peach = '#EB4F56',
    selectedLightBlue = '#42BAE6',
    selectedGreen = '#42D885',
    selectedGold = '#F5BE45',
    selectedRed = '#F1828F',
    selectedPurple = '#9666AD',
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
            selectedColor: Color.backgroundBlueDark,
            textColor: Color.white
        },
        [Theme.GREEN]: {
            backgroundColor: Color.selectedGreen,
            selectedColor: Color.selectedGreen,
            textColor: Color.white
        },
        [Theme.GOLD]: {
            backgroundColor: Color.selectedGold,
            selectedColor: Color.selectedGold,
            textColor: Color.white
        },
        [Theme.LIGHT_BLUE]: {
            backgroundColor: Color.selectedLightBlue,
            selectedColor: Color.selectedLightBlue,
            textColor: Color.white
        },
        [Theme.PURPLE]: {
            backgroundColor: Color.selectedPurple,
            selectedColor: Color.selectedPurple,
            textColor: Color.white
        },
        [Theme.RED]: {
            backgroundColor: Color.backgroundRedDark,
            selectedColor: Color.backgroundRedDark,
            textColor: Color.white
        }
    },
    [Mode.LIGHT]: {
        [Theme.BLUE]: {
            backgroundColor: Color.backgroundBlue,
            selectedColor: Color.shockBlue,
            textColor: Color.shockBlue
        },
        [Theme.GREEN]: {
            backgroundColor: Color.backgroundGreen,
            selectedColor: Color.selectedGreen,
            textColor: Color.selectedGreen
        },
        [Theme.GOLD]: {
            backgroundColor: Color.backgroundGold,
            selectedColor: Color.selectedGold,
            textColor: Color.selectedGold
        },
        [Theme.LIGHT_BLUE]: {
            backgroundColor: Color.backgroundLightBlue,
            selectedColor: Color.selectedLightBlue,
            textColor: Color.selectedLightBlue
        },
        [Theme.PURPLE]: {
            backgroundColor: Color.backgroundPurple,
            selectedColor: Color.selectedPurple,
            textColor: Color.selectedPurple
        },
        [Theme.RED]: {
            backgroundColor: Color.backgroundRed,
            selectedColor: Color.selectedRed,
            textColor: Color.selectedRed
        }
    }
```

## Text
```
export const textStyles = StyleSheet.create({
    large: {
        fontFamily: 'Montserrat-Bold',
        fontSize: 20,
        fontWeight: '700'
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

