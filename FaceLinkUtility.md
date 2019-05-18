``` cs
public interface FaceLink {

    FaceLink Up();
    FaceLink Down();
    FaceLink Left();
    FaceLink Right();
    FaceLink Get(ArrowDirection direction, int iteration = 1);
}
```