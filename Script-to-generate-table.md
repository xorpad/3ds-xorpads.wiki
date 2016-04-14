        #!/usr/bin/env bash

        shopt -s nullglob

        # Use RomCenter numbered dats

        print_table() {
                echo
                echo "Number | Title | CRC32 | Exheader Xorpad"
                echo "-------|-------|-------|----------------"

                while IFS="$(printf '\xac')" read -r _ title _ _ _ _ crc _; do
                        [ -n "$crc" ] || continue
                        xorpad=$(echo *.${crc,,}.Main.exheader.xorpad)
                        read -r number _ title <<< "$title"
                        echo "$number | $title | $crc | ${xorpad:+"[$xorpad](../raw/master/$xorpad)"}"
                done

                echo
        }

        echo "# No-Intro 3DS Exheader Xorpads"
        echo
        echo "## Nintendo - Nintendo 3DS"

        print_table < "./Nintendo - Nintendo 3DS ("[0-9]*.dat

        echo "## Nintendo - Nintendo 3DS (DLC)"

        print_table < "./Nintendo - Nintendo 3DS (DLC) "*.dat
