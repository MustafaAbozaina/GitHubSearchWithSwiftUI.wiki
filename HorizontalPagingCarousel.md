<img width="329" alt="image" src="https://github.com/MustafaAbozaina/GitHubSearchWithSwiftUI/assets/19491248/0b01e4ba-69df-4667-861c-a2456904dcfe">

![image](https://github.com/MustafaAbozaina/GitHubSearchWithSwiftUI/assets/19491248/2d753fdb-46d2-4e7f-a8bf-f1aec03fa1d8)

https://github.com/MustafaAbozaina/GitHubSearchWithSwiftUI/assets/19491248/50b21b0f-cc09-456a-8908-a08fd94c9e2b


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

### Example of using It

```Swift 
VStack {
                HorizontalPagingCarousel(views: views,
                                         cardHeight: 138,
                                         spacingBetweenCards: 8,
                                         sideCardPortionWidth: 8,
                                         paddingToSuperView: 16,
                                         currentCardIndex: { index in
                    selectedIndex = index
                }, tappedCardIndex: { index in
                    
                }, onScrollStart: {
                    scrollviewObservable?.isScrolling = false
                }, onScrollEnd: {
                    scrollviewObservable?.isScrolling = true
                })
                LinesPageControl(numberOfPages: views.count,
                                 lineWidth: 98,
                                 currentPage: $selectedIndex
                )
                .padding(.top, 8)
            }
```