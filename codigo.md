## TetrisApp

### Código

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(TetrisApp());
}

class TetrisApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: TetrisScreen(),
    );
  }
}

class TetrisScreen extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      backgroundColor: Color(0xFF3A3A3A), // Fundo cinza escuro
      body: Center(
        child: Container(
          width: 300,
          height: 600,
          decoration: BoxDecoration(
            color: Color(0xFFD3D3A8), // Cor do fundo retro
            borderRadius: BorderRadius.circular(20),
          ),
          child: Column(
            mainAxisAlignment: MainAxisAlignment.center,
            children: [
              Text(
                'Tetris',
                style: TextStyle(
                  fontSize: 40,
                  color: Colors.black,
                  fontFamily: 'Pixeled', // Fonte customizada para estilo pixelado
                ),
              ),
              SizedBox(height: 20),
              MenuButton(title: 'Biografia'),
              MenuButton(title: 'Gameboy'),
              MenuButton(title: 'Outros Jogos'),
            ],
          ),
        ),
      ),
    );
  }
}

class MenuButton extends StatelessWidget {
  final String title;

  const MenuButton({required this.title});

  @override
  Widget build(BuildContext context) {
    return Padding(
      padding: const EdgeInsets.symmetric(vertical: 8.0),
      child: TextButton(
        onPressed: () {},
        style: TextButton.styleFrom(
          padding: EdgeInsets.symmetric(horizontal: 40, vertical: 10),
          backgroundColor: Colors.black,
          shape: RoundedRectangleBorder(
            borderRadius: BorderRadius.circular(20),
          ),
        ),
        child: Text(
          title,
          style: TextStyle(
            fontSize: 20,
            color: Color(0xFFD3D3A8),
            fontFamily: 'Pixeled',
          ),
        ),
      ),
    );
  }
}

