## Código TetrisApp

### Menu 

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(TetrisApp());
}

class TetrisApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        backgroundColor: Color(0xFF4D4D4D),
        body: Center(
          child: TetrisScreen(),
        ),
      ),
    );
  }
}

class TetrisScreen extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Container(
      width: 300,
      height: 600,
      decoration: BoxDecoration(
        color: Color(0xFFB7C69E),
        borderRadius: BorderRadius.circular(20),
      ),
      child: Column(
        mainAxisAlignment: MainAxisAlignment.center,
        children: [
          TetrisText('Tetris', fontSize: 40),
          SizedBox(height: 30),
          TetrisButton(text: 'Biografia'),
          SizedBox(height: 20),
          TetrisButton(text: 'Gameboy'),
          SizedBox(height: 20),
          TetrisButton(text: 'Outros Jogos'),
        ],
      ),
    );
  }
}

class TetrisText extends StatelessWidget {
  final String text;
  final double fontSize;

  TetrisText(this.text, {this.fontSize = 24});

  @override
  Widget build(BuildContext context) {
    return Text(
      text,
      style: TextStyle(
        fontFamily: 'monospace',
        fontSize: fontSize,
        color: Colors.black,
      ),
    );
  }
}

class TetrisButton extends StatelessWidget {
  final String text;

  TetrisButton({required this.text});

  @override
  Widget build(BuildContext context) {
    return Container(
      padding: EdgeInsets.symmetric(vertical: 8, horizontal: 16),
      decoration: BoxDecoration(
        color: Color(0xFF4D4D4D),
        borderRadius: BorderRadius.circular(12),
      ),
      child: TetrisText(text, fontSize: 18),
    );
  }
}
```
### Tela biografia 

### Tela OutrosJogos 

### Tela Gameboy