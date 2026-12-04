# dna-sequence-translator
Program Python sederhana untuk transkripsi dan translasi untai DNA menjadi mRNA dan asam amino.

# DNA Sequence Analyzer & Translator
# Dibuat oleh Alexander Jeremy Popang

def analisis_dna(urutan_dna):
    dna = urutan_dna.upper().strip()
    
    # Validasi basa nitrogen
    for basa in dna:
        if basa not in ['A', 'T', 'C', 'G']:
            return "Error: Urutan DNA hanya boleh berisi basa A, T, C, dan G."

    # 1. Untai Komplementer DNA (A-T, C-G)
    pasangan_dna = {'A': 'T', 'T': 'A', 'C': 'G', 'G': 'C'}
    komplemen = "".join([pasangan_dna[basa] for basa in dna])

    # 2. Transkripsi menjadi mRNA (T berubah menjadi U)
    mrna = dna.replace('T', 'U')

    # 3. Translasi mRNA menjadi Asam Amino (Kodon)
    tabel_kodon = {
        'AUG': 'Met (Start)', 'UUU': 'Phe', 'UUC': 'Phe', 'UUA': 'Leu', 'UUG': 'Leu',
        'UCU': 'Ser', 'UCC': 'Ser', 'UCA': 'Ser', 'UCG': 'Ser',
        'UAU': 'Tyr', 'UAC': 'Tyr', 'UAA': 'STOP', 'UAG': 'STOP', 'UGA': 'STOP',
        'UGU': 'Cys', 'UGC': 'Cys', 'UGG': 'Trp', 'CUU': 'Leu', 'CUC': 'Leu',
        'CUA': 'Leu', 'CUG': 'Leu', 'CCU': 'Pro', 'CCC': 'Pro', 'CCA': 'Pro',
        'CCG': 'Pro', 'CAU': 'His', 'CAC': 'His', 'CAA': 'Gln', 'CAG': 'Gln',
        'CGU': 'Arg', 'CGC': 'Arg', 'CGA': 'Arg', 'CGG': 'Arg', 'AUU': 'Ile',
        'AUC': 'Ile', 'AUA': 'Ile', 'ACU': 'Thr', 'ACC': 'Thr', 'ACA': 'Thr',
        'ACG': 'Thr', 'AAU': 'Asn', 'AAC': 'Asn', 'AAA': 'Lys', 'AAG': 'Lys',
        'AGU': 'Ser', 'AGC': 'Ser', 'AGA': 'Arg', 'AGG': 'Arg', 'GUU': 'Val',
        'GUC': 'Val', 'GUA': 'Val', 'GUG': 'Val', 'GCU': 'Ala', 'GCC': 'Ala',
        'GCA': 'Ala', 'GCG': 'Ala', 'GAU': 'Asp', 'GAC': 'Asp', 'GAA': 'Glu',
        'GAG': 'Glu', 'GGU': 'Gly', 'GGC': 'Gly', 'GGA': 'Gly', 'GGG': 'Gly'
    }

    asam_amino = []
    for i in range(0, len(mrna) - 2, 3):
        kodon = mrna[i:i+3]
        asam_amino.append(tabel_kodon.get(kodon, '?'))

    # Hitung persentase GC-Content
    gc_content = ((dna.count('G') + dna.count('C')) / len(dna)) * 100

    return f"""
    === HASIL ANALISIS SEKUENS DNA ===
    DNA Template : 5'- {dna} -3'
    DNA Komplemen: 3'- {komplemen} -5'
    Hasil mRNA   : 5'- {mrna} -3'
    Asam Amino   : {' - '.join(asam_amino)}
    GC-Content   : {gc_content:.2f}%
    """

# Contoh penggunaan program
if __name__ == "__main__":
    sampel_dna = "ATGGCCATTGTAATGGGCCGCTGAAAGGGTGCCCGATAG"
    print(analisis_dna(sampel_dna))

