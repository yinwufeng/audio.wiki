#批量把未知格式音频转成16000HZ 16位  单声道 的wav,用于阿里云SpeechRecognizerDemo
#!/bin/sh
 
Folder_A="/Users/caoliangbo/Downloads/2"
for file_a in ${Folder_A}/*
do
    in_filename=`basename $file_a`
    out_filename=${in_filename}".wav"
    ffmpeg -i $in_filename -ar 16000 -ac 1 -acodec pcm_s16le $out_filename
done