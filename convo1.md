Arre bhau, bilkul simple language mein samjha deta hoon dono ko, step by step:

### 1. `sed -n` → "Silent mode" ya "Quiet mode"

Normal sed har line ko process karta hai aur **by default har line ko print kar deta hai** (chahe tumne kuch replace kiya ho ya nahi).

`-n` lagane se sed **chup ho jata hai** → matlab ab wo automatically kuch bhi print nahi karega.  
Sirf wahi lines print hongi jinka tum **explicitly** `p` command se bolenge.

**Example bina -n ke:**
```bash
echo -e "1 hello\n2 world\n3 bye" | sed 's/hello/hi/'
```
Output:
```
1 hi      ← ye line print hui kyunki replace hua
2 world   ← ye line bhi print ho gayi (kyunki sed by default print karta hai)
3 bye     ← ye bhi print ho gayi
```

**Ab -n laga ke:**
```bash
echo -e "1 hello\n2 world\n3 bye" | sed -n 's/hello/hi/p'
```
Output:
```
1 hi      ← sirf ye line print hui kyunki humne 'p' bola
```
`-n` + `p` = sirf matching lines print karo → ye bahut common pattern hai (jaise grep jaisa kaam).

### 2. `sed -e` → "Expression" ya extra command add karne ke liye

`-e` ka matlab hai "ye jo string de raha hoon, ise ek command/script samjho".

Agar tumhe **ek se zyada commands** chalane hain, tab har command ke saamne `-e` lagate hain.

**Example (do kaam ek saath):**
```bash
sed -e 's/dog/cat/' -e 's/cat/tiger/' file.txt
```
Ya short form mein:
```bash
sed -e 's/dog/cat/' -e 's/cat/tiger/' file.txt
```

Agar command chhoti hai to bina -e ke bhi likh sakte ho, lekin multiple commands mein -e zaruri ho jata hai.

**Bina -e ke multiple commands (galat):**
```bash
sed 's/hello/hi/' 's/bye/tata/' file.txt   ← ye galat hai, sed confuse ho jayega
```

**Sahi tarika:**
```bash
sed -e 's/hello/hi/' -e 's/bye/tata/' file.txt
```

Ya phir ek hi -e mein semicolon se likho (ye bhi chalta hai):
```bash
sed -e 's/hello/hi/; s/bye/tata/' file.txt
```

### Short mein yaad rakhne wala funda:

| Option | Kaam kya karta hai?                    | Kab use karte hain?                          |
|--------|-----------------------------------------|----------------------------------------------|
| `-n`   | Sed ko chup kar deta hai (auto print off) | Jab sirf matching lines print karni ho (`p` ke saath) |
| `-e`   | Extra command add karne ke liye         | Jab 1 se zyada sed commands chalane hon      |

**Sabse common combination jo roz kaam aata hai:**
```bash
sed -n '/pattern/p' file.txt    → grep jaisa kaam (sirf matching lines dikhao)
sed -e 'cmd1' -e 'cmd2' file.txt → do alag-alag kaam ek saath
```

Samajh gaya bhau? Ab tu sed ka bawal boss ban jayega! 🚀  
Koi aur doubt ho to bol dena.
