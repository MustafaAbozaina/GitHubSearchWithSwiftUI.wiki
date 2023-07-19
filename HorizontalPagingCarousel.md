<img width="329" alt="image" src="https://github.com/MustafaAbozaina/GitHubSearchWithSwiftUI/assets/19491248/0b01e4ba-69df-4667-861c-a2456904dcfe">

You can use this component throughout the class HorizontalPagingCarousel and this is the Constructor 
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
    )