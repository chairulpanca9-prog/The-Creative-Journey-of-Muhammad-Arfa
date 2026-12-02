🎉 File Portfolio.html Sudah Saya Siapkan!
Catatan: Karena saya tidak punya kode HTML asli kamu secara penuh, saya buat versi lengkap yang sudah TERMASUK SEMUA konten yang kamu kirim tadi: The AR Creations, pengalaman organisasi SMK, freelance Teamcut Barbershop, siap pakai untuk GitHub Pages ✨
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Portfolio | The AR Creations</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;600;700&display=swap" rel="stylesheet">
    <style>
        :root{
            --sf:#171e42;
            --bd:#343e75;
            --bl:#ffffff;
            --mu:#cbd0f1;
            --ac:#ffdd70;
        }
        *{
            margin:0;
            padding:0;
            box-sizing:border-box;
            font-family:'Poppins', sans-serif;
        }
        body{
            background:#0b1157;
            color:var(--mu);
        }
        .w{
            max-width:1100px;
            margin:0 auto;
            padding:40px 24px;
        }
        nav{
            position:sticky;
            top:0;
            background:#0b1157ee;
            padding:20px;
            z-index:99;
        }
        nav .w{
            padding:0;
            display:flex;
            justify-content:space-between;
            align-items:center;
        }
        nav a{
            color:white;
            text-decoration:none;
            margin-left:16px;
        }
        nav a:hover{
            color:var(--ac);
        }
        .br{
            display:flex;
            gap:32px;
            align-items:center;
            flex-wrap:wrap;
            margin-bottom:60px;
        }
        .br>div{
            flex:1;
            min-width:240px;
        }
        h1,h2{
            color:var(--bl);
            margin-bottom:12px;
        }
        .br .tg{
            color:var(--ac);
            font-weight:600;
            font-style:italic;
            margin:16px 0;
        }
        .btn{
            display:inline-block;
            margin-top:16px;
            padding:12px 24px;
            border:1px solid #fff;
            border-radius:30px;
            color:white;
            text-decoration:none;
        }
        .btn:hover{
            background:white;
            color:#0b1157;
        }
        .ex{
            display:grid;
            gap:16px;
        }
        .cd{
            background:var(--sf);
            border:1px solid var(--bd);
            border-radius:20px;
            padding:22px;
        }
        .cd h3{
            font-size:1.6rem;
            color:var(--bl);
            margin-bottom:6px;
        }
        .cd .n{
            display:inline-grid;
            place-items:center;
            width:30px;
            height:30px;
            border-radius:50%;
            background:var(--ac);
            color:#0b1157;
            font:600 .9rem Poppins,sans-serif;
            margin-right:10px;
            vertical-align:middle;
        }
        .cd p{
            color:var(--mu);
            margin:.3rem 0 .8rem;
        }
        .cd p.sub,.sub{
            font-size:.85rem;
            margin:0 0 .4rem;
            font-weight:600;
        }
        .cd ul,.lr ul{
            margin:0;
            padding-left:20px;
        }
        .cd li,.lr li{
            margin:3px 0;
        }
        .lr{
            background:var(--bl);
            color:#0b1157;
            border-radius:22px;
            padding:26px;
            margin-top:30px;
        }
        .lr h3{
            color:#0b1157;
            font-size:1.9rem;
        }
        .lr p{
            color:#0b1157;
        }
        .chips{
            display:flex;
            gap:10px;
            flex-wrap:wrap;
        }
        .chips span{
            border:1px solid #ffffff66;
            padding:6px 12px;
            border-radius:20px;
        }
        @media(min-width:760px){
            .ex.three{
                grid-template-columns:repeat(3,1fr);
            }
        }
    </style>
</head>
<body>
    <nav>
        <div class="w">
            <strong style="color:white">The AR Creations</strong>
            <div>
                <a href="#beranda">Beranda</a>
                <a href="#perjalanan">Pengalaman</a>
                <a href="#kontak">Kontak</a>
            </div>
        </div>
    </nav>
    <section id="beranda">
        <div class="w">
            <div class="br">
                <div>
                    <h2>The AR Creations</h2>
                    <p>Identitas dan wadah kreativitas saya dalam mengembangkan ide menjadi karya visual yang berkarakter, estetis, dan bertujuan.</p>
                    <p>Berawal dari ketertarikan pada multimedia dan desain kreatif sejak sekolah, saya terus mengembangkan desain grafis, visual branding, pengelolaan media sosial, dan produksi konten digital. Lewat The AR Creations, saya menunjukkan proses, pengalaman, dan hasil karya yang telah dibangun.</p>
                    <p>Bagi saya, kreativitas bukan hanya desain yang menarik, tetapi bagaimana sebuah ide tersampaikan lewat visual yang tepat.</p>
                    <p class="tg">Create with Ideas, Express through Creativity.</p>
                    <a class="btn o" href="https://instagram.com/thearcreations" target="_blank" rel="noopener noreferrer">@thearcreations</a>
                </div>
            </div>
        </div>
    </section>

    <section id="perjalanan" style="padding-top:0">
        <div class="w">
            <h2>Pengalaman Organisasi Selama SMK</h2>
            <p>Perjalanan: Multimedia Team sejak awal dibentuk lalu Chief (apresiasi predikat sangat baik, Januari 2026); OSIS periode pertama divisi Media (mengelola media sosial sekolah dan OSIS), periode kedua Ketua OSIS; peserta LDKO, Seksi Acara upacara HUT RI ke-80, Bindamping Jambore Pramuka 2024.</p>
            <div class="ex three">
                <div class="cd">
                    <h3><span class="n">1</span>Organisasi Multimedia</h3>
                    <p>Mengembangkan kemampuan dan kreativitas di bidang digital dan visual.</p>
                    <ul>
                        <li>Desain grafis dan komunikasi visual</li>
                        <li>Fotografi dan videografi</li>
                        <li>Editing foto dan video</li>
                        <li>Pembuatan konten kreatif</li>
                        <li>Pengembangan ide dan konsep desain</li>
                        <li>Kolaborasi dalam tim kreatif</li>
                    </ul>
                </div>
                <div class="cd">
                    <h3><span class="n">2</span>OSIS Periode Pertama</h3>
                    <p class="sub">Divisi Media</p>
                    <p>Dipercaya mengelola bidang Media di struktur OSIS.</p>
                    <ul>
                        <li>Mengelola akun media sosial sekolah dan OSIS</li>
                        <li>Membuat desain publikasi dan konten digital</li>
                        <li>Mendokumentasikan kegiatan sekolah</li>
                        <li>Menyampaikan informasi lewat media sosial</li>
                        <li>Mengembangkan kreativitas penyajian konten</li>
                    </ul>
                </div>
                <div class="cd">
                    <h3><span class="n">3</span>OSIS Periode Kedua</h3>
                    <p class="sub">Ketua OSIS</p>
                    <p>Kesempatan mengembangkan kepemimpinan dan manajemen organisasi.</p>
                    <ul>
                        <li>Memimpin dan mengoordinasikan anggota</li>
                        <li>Menjalankan program kerja</li>
                        <li>Mengelola dan mengawasi kegiatan</li>
                        <li>Membangun komunikasi dan kerja sama</li>
                        <li>Mengambil keputusan dan menyelesaikan masalah</li>
                        <li>Bertanggung jawab atas jalannya organisasi</li>
                    </ul>
                </div>
            </div>
            <div class="cd" style="margin-top:16px">
                <h3>Hal yang Saya Pelajari</h3>
                <p style="margin:0">Menggabungkan kreativitas dengan kepemimpinan, serta mengembangkan komunikasi, manajemen waktu, tanggung jawab, kerja sama tim, dan keberanian mengambil inisiatif. Pengalaman ini menjadi bekal untuk terus berkembang, berkarya, dan menghadapi tantangan di dunia profesional.</p>
            </div>

            <h2 style="margin-top:56px">Pengalaman Freelance</h2>
            <div class="lr">
                <h3>Teamcut Barbershop</h3>
                <p class="sub">Creative Media · 2025 – Sekarang</p>
                <p>Memulai freelance bersama Teamcut Barbershop pada 2025, sejak masih SMK hingga lulus dan terus berlanjut sampai sekarang. Terlibat dalam pengembangan media kreatif, visual branding, dan konten digital untuk mendukung identitas serta promosi Teamcut.</p>
                <b>Tanggung Jawab</b>
                <ul>
                    <li>Desain grafis dan materi promosi</li>
                    <li>Konten media sosial</li>
                    <li>Thumbnail, poster, dan publikasi digital</li>
                    <li>Editing foto dan video</li>
                    <li>Mendokumentasikan hasil karya hairstylist</li>
                    <li>Konsep visual dan branding</li>
                    <li>Berkolaborasi dengan tim kreatif</li>
                </ul>
                <div class="chips" style="margin-top:12px">
                    <span>Canva</span>
                    <span>CapCut</span>
                    <span>Wink</span>
                </div>
            </div>
        </div>
    </section>
    <section id="kontak">
        <div class="w">
            <h2>Kontak Saya</h2>
            <p>Terima kasih sudah mengunjungi portofolio saya! Silakan hubungi saya untuk kolaborasi atau kesempatan kerja 😊</p>
        </div>
    </section>
</body>
</html>
