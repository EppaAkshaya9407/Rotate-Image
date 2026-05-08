# Rotate-Image
n = int(input("Enter size of matrix: "))
matrix = []
print("Enter matrix elements:")
for i in range(n):
    row = list(map(int, input().split()))
    matrix.append(row)
for i in range(n):
    for j in range(i, n):
        matrix[i][j], matrix[j][i] = matrix[j][i], matrix[i][j]
for row in matrix:
    row.reverse()
print("Rotated Matrix:")
for row in matrix:
    print(row)
