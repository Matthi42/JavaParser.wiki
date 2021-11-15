# Grammatik
Matthias Rall

Scanner und Parser werden in der .g4 Datei als Grammatik definiert (java.g4). Aus diesem kann dann mithilfe des IntelliJ Plugins für Antlr ein Parser, für den Einsatz in Java-Projekten, generiert werden. Das Tool gibt auch die Möglichkeit den ParsTree für Eingabestrings zu visualisieren.

Damit ANTLR Zeilenumbrüche und Tabs nicht versucht als Token zu lesen sondern diese ignoriert, wird Folgende Zeile Eingefügt:

`WS: [ \r\n\t] + -> skip;`

Am Anfang der Datei sind die Tokens definiert. Hier sind Auch einige definiert, die nicht verwendet werden und nicht in der Abstrakten Syntax vorkommen.
Tokens die nur zur Markierung da sind, wie zum Beispiel Klammern und Semikolons müssen bei einer g4- Grammatik nich definiert werden sondern 
können direkt verwendet werden.

Die Startregel der Grammatik ist `file`. Diese Erwartet mindestens eine Java Klasse gefolgt von End Of File.

Die Grammatik kann in einer .java Datei mehrere Klassen Parsen.

# AST
Matthias Rall

Die Abstrakte Syntax ist mithilfe einer Library für algebraische Datentypen für Java von Johannes Hüttinger erstellt.
Der Grund hierfür ist, dass sich ein Abstrakter- Syntax- Baum besonders gut mit einem Solchen Datentyp Abbilden lässt.

Um einen Solchen Datentyp zu definieren, wird eine Klasse erstellt und mit `@Sealed` annotiert.
Diese Klasse enthält dann weitere Klassen, die mit `@Case` annotiert werden. Diese Stellen die Optionen des Typs da.

```java
@Sealed
public class StatementExpression extends ASTA{
    @Case
    static class Assign{
        Expression assignee, payload;
    }
    @Case
    static class JNew{
        String jClass;
        List<Expression> parameters;
    }
    @Case
    static class MethodCall{
        Expression object;
        String methodName;
        List<Expression> parameters;
    }
}
```
Von der Libary werden Factory-Klassen erstell um Objekte dieser Klassen zu erstellen.

Jeder Datentyp ist mit einer toString()- Methode ausgestattet um Die Abstrakte Syntax Darstellen und Anzeigen zu können.

# ParseTreeWalker

Matthias Rall

Der Parser kann die Leere Klasse sowie Klassen, die nicht initialisierte Attribute haben und leere Methoden von dem von Antlr generierten ParseTree in einen  AST umwandeln.

Dafür wird zunächst in der Main.java Klasse der Parser aufgerufen. Dieser Generiert mit dem Lexer aus dem CharSteram der Eingegebenen Klasse einen TokenStream. Der Parser generiert daraus unter Angabe der Startregel  den ParseTree.

Um über diesen ParseTree zu Läufen und dabei den AST zu generieren, wird der File Visitor implementiert. Dieser implementiert Methoden aus einer von ANTR generierten Abstrakten Klasse dem JavaBaseVisitor. Für jeden möglichen Knoten des ParseTree wird Methode Implementiert, die einen Knoten des AST erzeugt dafür werden die Methoden des BaseListeners überschrieben.

Die Methode für das .java File wird in der Mainmethode aufgerufen und somit der AST generiert.

