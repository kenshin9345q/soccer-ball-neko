# Soccer Ball Neko

A timing game about a hand-drawn cat with a soccer ball on its tail. Stretch the tail, release when the ball fits in the ring, and see how long you can keep the streak going.

しっぽを伸ばして、サッカーボールが輪に入った瞬間に放す、手描きの猫のタイミングゲーム。

![The cat stretches its tail into the ring and scores two hits in a row](media/demo.gif)

## Play

1. Open `index.html` in a browser.
2. Press and hold the bottom button (**おして、のばす**). Release when the ball is fully inside the ring. You can also drag the tail upward.
3. Chain hits to unlock little phrases from the cat. Tap **ことば** to have the cat show the phrases you've collected.

## How it works

Vanilla JavaScript and Canvas 2D animate two sprites cut from the creator's hand-drawn pen artwork. A spring moves the tail, and each hit uses the same ball and ring positions drawn on screen. Web Audio adds optional sound, and local storage remembers your best streak and phrases.

## License

Code is licensed under the [MIT License](LICENSE). The artwork and demo GIF are all rights reserved by **kenshin9345q**.
