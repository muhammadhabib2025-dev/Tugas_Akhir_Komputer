\documentclass[11pt, a4paper]{article}

% --- UNIVERSAL PREAMBLE BLOCK ---
\usepackage[a4paper, top=2.5cm, bottom=2.5cm, left=2cm, right=2cm]{geometry}
\usepackage{fontspec}

\usepackage[indonesian, bidi=basic, provide=*]{babel}

\babelprovide[import, onchar=ids fonts]{indonesian}
\babelprovide[import, onchar=ids fonts]{english}

% Set default/Latin font to Sans Serif in the main (rm) slot
\babelfont{rm}{Noto Sans}

% Add because main language is not English
\usepackage{enumitem}
\setlist[itemize]{label=-}

\usepackage{amsmath, amssymb}
\usepackage{graphicx}

\title{\textbf{Tugas Akhir Aplikasi Komputer \\ Visualisasi dan Penyelesaian Numerik dengan EMT}}
\author{
    Nama: Muhammad Habib Yahya Khairullah \\
    NIM: 25030630044 \\
    Kelas: Matematika B
}
\date{\today}

\begin{document}

\maketitle

\section{Pendahuluan}
Laporan ini disusun sebagai bagian dari Tugas Akhir mata kuliah Aplikasi Komputer. Pembahasan berfokus pada penyelesaian numerik dan visualisasi grafik menggunakan perangkat lunak \textit{Euler Math Toolbox} (EMT) untuk fungsi polinomial:
\begin{equation}
    f(x) = x^3 - 4x + 1
\end{equation}

\section{Hasil Komputasi dan Grafik}
Berdasarkan hasil eksekusi pada berkas \texttt{tugas\_01.emt}, diperoleh nilai akar persamaan pada selang $[0, 1]$ adalah $x \approx 0.2541$. Visualisasi grafik fungsi tersebut ditunjukkan pada Gambar \ref{fig:grafik1}.

\begin{figure}[htbp]
  \centering
  \framebox{\parbox{0.8\textwidth}{\centering
    \vspace{3cm}
    \textbf{Image Placeholder (grafik\_fungsi\_1.png)} \\
    \small\textit{Grafik fungsi $f(x) = x^3 - 4x + 1$ hasil ekspor dari EMT.}
    \vspace{3cm}
  }}
  \caption{Grafik fungsi $f(x) = x^3 - 4x + 1$ hasil plot EMT.}
  \label{fig:grafik1}
\end{figure}

\section{Kesimpulan}
Komputasi menggunakan EMT mempermudah pencarian akar persamaan non-linear sekaligus menghasilkan grafik yang dapat langsung diintegrasikan ke dalam dokumen laporan \LaTeX.

\end{document}
