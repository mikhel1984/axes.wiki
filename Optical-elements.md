
**Axes** creates optical matrices according sequence of elements. Each element must be represented as (_type_ _value1_ [_value2_]), where _value2_ is optional. There are several elements that can be used in program now:
* (T dist [n]) - free space propagation, dist - distance, n - refractive index
* (R rad)      - surface, rad - radius of curvature
* (P f)        - thin lens, f - focus distance 
* (Q rad)      - reflective surface, rad - radius of curvature
* (M m00 m01 m10 m11) - arbitrary matrix
* ("filename") - file with description of elements

In **Axes** you can write elements from object to image in natural way (while in optics you have to write matrices from image to object for getting the right result). 

You can store element description in text files. Rules are the same: each row must contain list of data which format was described above. Each file can contain the references to other files. You also can describe the whole system in one file, if you want. 