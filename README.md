# Ontologi Silsilah Keluarga — Panduan Protégé (Bahasa Indonesia)

README ini menjelaskan cara membuat ontologi silsilah keluarga dari nol di Protégé. Anda akan membuat kelas, properti objek dan data, individu (instance), menambahkan aturan SWRL, lalu menjalankan reasoner untuk melihat inferensi otomatis.

Catatan: Anda bebas memakai IRI dasar (base IRI) sendiri atau menggunakan yang dibuat otomatis oleh Protégé. Pada panduan ini, IRI spesifik tidak dicantumkan.

## Membuat Kelas (Classes)

Di tab Entities → Classes, buat:

- Person
- Man: SubClassOf Person; DisjointWith Woman
- Woman: SubClassOf Person
- Parent: SubClassOf Person; EquivalentTo Person and (hasChild some Person)
- Deceased: SubClassOf Person; EquivalentTo Person and (hasDOD some xsd:date)

Tips: Untuk “EquivalentTo”, buka editor ekspresi kelas dan masukkan ekspresi di atas.

## Membuat Object Properties

Di Entities → Object properties. Kecuali disebutkan, gunakan Domain: Person, Range: Person.

Relasi inti

- hasParent: Domain Person, Range Person
- hasChild: InverseOf hasParent, Domain Person, Range Person
- hasSiblings: Domain Person, Range Person, InverseOf itself (makes it symmetric) and mark as Transitive
- hasBrother: SubPropertyOf hasSiblings
- hasSister: SubPropertyOf hasSiblings
- hasSpouse: InverseOf itself (symmetric), Domain Person, Range Person
- hasHusband: SubPropertyOf hasSpouse
- hasWife: SubPropertyOf hasSpouse

Urutan kakak/adik

- hasOlderBrother: SubPropertyOf hasBrother and hasSiblings
- hasYoungerBrother: SubPropertyOf hasBrother and hasSiblings
- hasOlderSister: SubPropertyOf hasSister and hasSiblings
- hasYoungerSister: SubPropertyOf hasSister and hasSiblings

Keluarga besar (property chain)

- hasAunt: SubPropertyOf topObjectProperty; Domain Person, Range Person
  - Property chain: hasParent o hasSister → hasAunt
- hasUncle: SubPropertyOf topObjectProperty; Domain Person, Range Person
  - Property chain: hasParent o hasBrother → hasUncle
- hasCousin: SubPropertyOf topObjectProperty; Domain Person, Range Person
  - Property chain: hasParent o hasSiblings o hasChild → hasCousin
- hasGrandParent: SubPropertyOf topObjectProperty; Domain Person, Range Person
  - Property chain: hasParent o hasParent → hasGrandParent
- hasGrandFather: SubPropertyOf hasGrandParent
  - Property chain: hasParent o hasFather → hasGrandFather
- hasGrandMother: SubPropertyOf hasGrandParent
  - Property chain: hasParent o hasMother → hasGrandMother
- hasGrandChild: SubPropertyOf topObjectProperty; InverseOf hasGrandParent
  - Property chain: hasChild o hasChild → hasGrandChild
- hasGrandSon: SubPropertyOf hasGrandChild
  - Property chain: hasChild o hasSon → hasGrandSon
- hasGrandDaughter: SubPropertyOf hasGrandChild
  - Property chain: hasChild o hasDaughter → hasGrandDaughter
- hasGreatGrandParent: SubPropertyOf topObjectProperty
  - Property chain: hasParent o hasGrandParent → hasGreatGrandParent
- hasGreatGrandChild: SubPropertyOf topObjectProperty; InverseOf hasGreatGrandParent
  - Property chain: hasChild o hasGrandChild → hasGreatGrandChild
- hasGreatGrandFather: SubPropertyOf hasGreatGrandParent
  - Property chain: hasParent o hasGrandFather → hasGreatGrandFather
- hasGreatGrandMother: SubPropertyOf hasGreatGrandParent
  - Property chain: hasParent o hasGrandMother → hasGreatGrandMother
- hasParentInLaw: SubPropertyOf topObjectProperty; Domain Person, Range Person
  - Property chain: hasSpouse o hasParent → hasParentInLaw
- hasFatherInLaw: SubPropertyOf hasParentInLaw
  - Property chain: hasSpouse o hasFather → hasFatherInLaw
- hasMotherInLaw: SubPropertyOf hasParentInLaw
  - Property chain: hasSpouse o hasMother → hasMotherInLaw

Specializations without extra axioms

- hasFather: SubPropertyOf hasParent
- hasMother: SubPropertyOf hasParent
- hasSon: SubPropertyOf hasChild
- hasDaughter: SubPropertyOf hasChild

Cara menambahkan property chain di Protégé:

- Buka properti (misal: hasAunt) → Property chain (RHS) → Add new chain → pilih properti berurutan, contoh: hasParent ∘ hasSister.

## Membuat Data Properties

In Entities > Data properties:

- hasFirstName: Functional, Domain Person, Range xsd:string
- hasLastName: Functional, Domain Person, Range xsd:string
- hasDOB: Domain Person, Range xsd:date
- hasDOBYear: Functional, Domain Person, Range xsd:integer
- hasDOD: Domain Person, Range xsd:date
- hasAge: Functional, Domain Person, Range xsd:integer
- hasSex: Domain Person, Range xsd:string
- hasMariageName: Functional, Domain Woman, Range xsd:string

Catatan: ejaan "hasMariageName" mengikuti berkas contoh.

## Menambahkan Individu (Instances)

Di Entities → Individuals, buat sesuai berikut. Gunakan format tanggal xsd:date (YYYY-MM-DD) dan integer untuk tahun.

Individu:

- Alan

  - Types: Man, Person
  - hasFirstName: "Alan"
  - hasLastName: "Grant"
  - hasDOB: 1975-08-20
  - hasDOBYear: 1975
  - hasSpouse: Susan
  - hasChild: John

- Susan

  - Types: Woman, Person
  - hasFirstName: "Susan"
  - hasLastName: "Smith"
  - hasDOB: 1975-09-20
  - hasDOBYear: 1975
  - hasDOD: 2000-01-01
  - hasSpouse: Alan

- John

  - Types: Man, Person
  - hasFirstName: "John"
  - hasLastName: "Grant"
  - hasDOB: 2000-06-20
  - hasDOBYear: 2000
  - hasParent: Alan
  - hasSpouse: Mary
  - hasChild: Jim, Tom

- Jim

  - Types: Man, Person
  - hasFirstName: "Jim"
  - hasLastName: "Grant"
  - hasDOB: 2025-06-20
  - hasDOBYear: 2025
  - hasParent: John

- Tom

  - Types: Man, Person
  - hasFirstName: "Tom"
  - hasLastName: "Grant"
  - hasDOB: 2024-06-20
  - hasDOBYear: 2024
  - hasParent: John

- Bob

  - Types: Man, Person
  - hasFirstName: "Bob"
  - hasLastName: "Holand"
  - hasDOB: 1975-11-20
  - hasDOBYear: 1975
  - hasParent: Dave
  - hasSpouse: Jane
  - hasChild: Ann, Mary, Scott, Sue

- Jane

  - Types: Woman, Person
  - hasFirstName: "Jane"
  - hasLastName: "Mary"
  - hasDOB: 1975-12-20
  - hasDOBYear: 1975
  - hasSpouse: Bob

- Dave

  - Types: Man, Person
  - hasFirstName: "Dave"
  - hasLastName: "Holand"
  - hasDOB: 1950-05-10
  - hasDOBYear: 1950
  - hasSpouse: Hanna
  - hasChild: Bob

- Hanna

  - Types: Woman, Person
  - hasFirstName: "Hanna"
  - hasLastName: "Lincoln"
  - hasDOB: 1950-06-10
  - hasDOBYear: 1950
  - hasSpouse: Dave

- Ann

  - Types: Woman, Person
  - hasFirstName: "Ann"
  - hasLastName: "Holand"
  - hasDOB: 2003-11-20
  - hasDOBYear: 2003
  - hasParent: Bob

- Mary

  - Types: Woman, Person
  - hasFirstName: "Mary"
  - hasLastName: "Holand"
  - hasDOB: 2000-07-20
  - hasDOBYear: 2000
  - hasParent: Bob
  - hasSpouse: John

- Scott

  - Types: Man, Person
  - hasFirstName: "Scott"
  - hasLastName: "Holand"
  - hasDOB: 2002-09-20
  - hasDOBYear: 2002
  - hasParent: Bob
  - hasSpouse: Stephanie
  - hasChild: Janice, Sarah, Tommy

- Stephanie

  - Types: Woman, Person
  - hasFirstName: "Stephanie"
  - hasLastName: "Yen"
  - hasDOB: 2000-10-20
  - hasDOBYear: 2000
  - hasSpouse: Scott

- Janice

  - Types: Woman, Person
  - hasFirstName: "Janice"
  - hasLastName: "Holand"
  - hasDOB: 2023-06-20
  - hasDOBYear: 2023
  - hasDOD: 2023-09-20
  - hasParent: Scott

- Sarah

  - Types: Woman, Person
  - hasFirstName: "Sarah"
  - hasLastName: "Holand"
  - hasDOB: 2025-06-20
  - hasDOBYear: 2025
  - hasParent: Scott

- Sue

  - Types: Woman, Person
  - hasFirstName: "Sue"
  - hasLastName: "Holand"
  - hasDOB: 2001-07-20
  - hasDOBYear: 2001
  - hasParent: Bob

- Tommy
  - Types: Man, Person
  - hasFirstName: "Tommy"
  - hasLastName: "Holand"
  - hasDOB: 2024-06-20
  - hasDOBYear: 2024
  - hasParent: Scott

Tips: Untuk relasi orang tua–anak, cukup isi salah satu (hasParent atau hasChild); inversnya akan diinferensikan reasoner.

## Aturan SWRL (Opsional)

Buka tab SWRL di Protégé dan tambahkan aturan berikut. Anda boleh menyesuaikan sesuai kebutuhan.

Aturan (SWRL):

```swrl
# (R1) hasHusband: turunan dari hasSpouse + Man
Person(?p1) ^ Person(?p2) ^ hasSpouse(?p1, ?p2) ^ Man(?p2) -> hasHusband(?p1, ?p2)

# (R2) hasWife: turunan dari hasSpouse + Woman
Person(?p1) ^ Person(?p2) ^ hasSpouse(?p1, ?p2) ^ Woman(?p2) -> hasWife(?p1, ?p2)

# (R3) hasDaughter: anak bertipe Woman
Person(?p) ^ Person(?c) ^ hasChild(?p, ?c) ^ Woman(?c) -> hasDaughter(?p, ?c)

# (R4) hasSon: anak bertipe Man
Person(?p) ^ Person(?c) ^ hasChild(?p, ?c) ^ Man(?c) -> hasSon(?p, ?c)

# (R5) Berbagi anak via pernikahan (p1 → p2)
Person(?p1) ^ Person(?p2) ^ Person(?c) ^ hasSpouse(?p1, ?p2) ^ hasChild(?p1, ?c) -> hasChild(?p2, ?c)

# (R6) Berbagi anak via pernikahan (p2 → p1)
Person(?p1) ^ Person(?p2) ^ Person(?c) ^ hasSpouse(?p1, ?p2) ^ hasChild(?p2, ?c) -> hasChild(?p1, ?c)

# (R7) Siblings: dua anak yang memiliki parent yang sama dan berbeda individu
Person(?p) ^ Person(?c1) ^ Person(?c2) ^ hasParent(?c1, ?p) ^ hasParent(?c2, ?p) ^ differentFrom(?c1, ?c2) -> hasSiblings(?c1, ?c2)

# (R8) hasSister dari hasSiblings + Woman
Person(?p1) ^ Person(?p2) ^ hasSiblings(?p1, ?p2) ^ Woman(?p2) -> hasSister(?p1, ?p2)

# (R9) hasBrother dari hasSiblings + Man
Person(?p1) ^ Person(?p2) ^ hasSiblings(?p1, ?p2) ^ Man(?p2) -> hasBrother(?p1, ?p2)

# (R10) hasYoungerBrother: bandingkan DOB (p2 lebih muda dari p1)
hasBrother(?p1, ?p2) ^ hasDOB(?p1, ?dob1) ^ hasDOB(?p2, ?dob2) ^ swrlb:greaterThan(?dob2, ?dob1) -> hasYoungerBrother(?p1, ?p2)

# (R11) hasOlderBrother: bandingkan DOB (p2 lebih tua dari p1)
hasBrother(?p1, ?p2) ^ hasDOB(?p1, ?dob1) ^ hasDOB(?p2, ?dob2) ^ swrlb:lessThan(?dob2, ?dob1) -> hasOlderBrother(?p1, ?p2)

# (R12) hasYoungerSister: bandingkan DOB (p2 lebih muda dari p1)
hasSister(?p1, ?p2) ^ hasDOB(?p1, ?dob1) ^ hasDOB(?p2, ?dob2) ^ swrlb:greaterThan(?dob2, ?dob1) -> hasYoungerSister(?p1, ?p2)

# (R13) hasOlderSister: bandingkan DOB (p2 lebih tua dari p1)
hasSister(?p1, ?p2) ^ hasDOB(?p1, ?dob1) ^ hasDOB(?p2, ?dob2) ^ swrlb:lessThan(?dob2, ?dob1) -> hasOlderSister(?p1, ?p2)

# (R14) hasSex = "male" untuk Man
Man(?p) -> hasSex(?p, "male")

# (R15) hasSex = "female" untuk Woman
Woman(?p) -> hasSex(?p, "female")

# (R16) hasMariageName: gabungkan firstName istri + spasi + lastName suami
Woman(?w) ^ hasHusband(?w, ?h) ^ hasFirstName(?w, ?fn) ^ hasLastName(?h, ?ln) ^ swrlb:stringConcat(?mn, ?fn, " ", ?ln) -> hasMariageName(?w, ?mn)

# (R17) hasAge: 2025 - hasDOBYear
Person(?p) ^ hasDOBYear(?p, ?bYear) ^ swrlb:subtract(?age, 2025, ?bYear) -> hasAge(?p, ?age)
```

Catatan: Beberapa built-in SWRL (stringConcat, subtract) membutuhkan SWRLTab/SWRLAPI (biasanya sudah termasuk). Perbandingan tanggal bekerja pada xsd:date.

## Menjalankan Reasoner

1. Reasoner → Pellet → Start reasoner
2. Cek hasil inferensi:

- Siblings terisi otomatis dari aturan berbagi parent
- hasHusband/hasWife dari hasSpouse + tipe gender
- Son/Daughter dari tipe anak
- Keluarga besar (aunt/uncle/cousin/grand-\*) dari property chain

Jika belum terlihat, pastikan aturan aktif dan data individu (DOB, tipe) lengkap.
