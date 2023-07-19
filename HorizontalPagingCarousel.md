<img width="329" alt="image" src="https://github.com/MustafaAbozaina/GitHubSearchWithSwiftUI/assets/19491248/0b01e4ba-69df-4667-861c-a2456904dcfe">

![image](https://github.com/MustafaAbozaina/GitHubSearchWithSwiftUI/assets/19491248/2d753fdb-46d2-4e7f-a8bf-f1aec03fa1d8)

## You can use this component throughout the class HorizontalPagingCarousel.
## You can configure this component with the following options 

- Carousel Card Height 
- Spacing between Cards 
- The Side portion appears of the next or previous card 
- How the space look like between the card and the Screen boundary 
- You have callbacks:-  
   - For the current Index of the card 
   - Tapped card index 
   - When scrolling starts
   - When scrolling ends 
   - When Animation Completed 

```struct HorizontalPagingCarousel<ChildrenViews: View>: View {

    let views: [ChildrenViews]
    let spacingBetweenCards: CGFloat
    let sideCardPortionWidth: CGFloat
    let paddingToSuperView: CGFloat
    let cardHeight: CGFloat
    let currentCardIndex: ((Int) -> ())?
    let tappedCardIndex: ((Int) -> ())?
    let screenWidth: CGFloat
    let onScrollStart: (() -> ())?
    let onScrollEnd: (() -> ())?
    let animationCompleted: (() -> ())?
    
    init(views: [ChildrenViews],
         cardHeight: CGFloat,
         spacingBetweenCards: CGFloat = 8,
         sideCardPortionWidth: CGFloat = 8,
         paddingToSuperView: CGFloat = 16,
         screenWidth: CGFloat = UIScreen.calculatedWidth,
         currentCardIndex: ((Int) -> ())?,
         tappedCardIndex: ((Int) -> ())? = nil,
         onScrollStart: (() -> ())? = nil,
         onScrollEnd: (() -> ())? = nil,
         animationCompleted: (() -> ())? = nil
    ) {
        self.views = views
        self.cardHeight = cardHeight
        self.currentCardIndex = currentCardIndex
        self.tappedCardIndex = tappedCardIndex
        self.paddingToSuperView = paddingToSuperView
        self.screenWidth = screenWidth
        self.spacingBetweenCards = spacingBetweenCards
        self.sideCardPortionWidth = sideCardPortionWidth
        self.onScrollStart = onScrollStart
        self.onScrollEnd = onScrollEnd
        self.animationCompleted = animationCompleted
    }```